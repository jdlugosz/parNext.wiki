The Cohort Manager is central to allowing a ECC algorithm to be "dropped in" without worrying about how blocks are arranged or how parity blocks are written to files.

In principle, the ECC algorithm is fed all the correct blocks making up a cohort.  For *correcting*, it gives you a list of all the blocks that are available and which positions they are in.  For *generating* it further helps you divide up the work without coding bugs.

To calculate a parity block `P[j]`, the ECC algorithm code computes a function on each source block (in the cohort) and combines the results into a single block.  The function computed depends on the value of j, as well as which source block i is being processed.  The combining function is (for all ECC algorithms surveyed) a simple XOR, but it is not necessary to be that simple and this combining step can also be specified as part of the ECC code.

    P[j]= f(j,1,S[1]) ⊕ f(j,2,S[2]) ⊕ ⋯ ⊕ f(j,Smax,S[Smax])

At minimum, all you need is to supply the function `f` that reads from one block and writes another.  That is not efficient for large cohorts, though, so the *manager* facilitates fancier usage.

If there are more blocks than fit in memory, you have to decide how to break up the work to minimize swapping.  Or, if using multiple processors, you need to coordinate the work between them.  Nibbling away at the computation can be approached in different ways, like the different ways of eating an ear of corn: you can go back and forth like a typewriter, or around like a barber pole, or really "process" each kernel in any order you feel like.

Every source block `S[i]` is used for every `P[j]` calculation.  You can choose to load some set of source blocks and calculate every `f(j,i,S[i])` on them, so you are then done with those source blocks and can forget them.  Or, you can process all the source blocks for a subset of parity blocks, and now you need to re-load source blocks but never re-load a partial parity block.  For large data sets and high redundancy, it will be subsetting both directions at once.

With a `cohort` object, you give it a *plan*, and specify a range of `j` and a range of `i`.  It will load all source blocks in that range and provide an output block for partial results for each j.  When you submit the completed result blocks, the library will automatically combine the partial results for each `P[j]`.

Automatically combining partial results is important for multi-threading and distributed processing.  You (the ECC code and the plan code) never worry about mutual exclusion: the S blocks are read only and the partial result blocks are handed out to each plan call.

More interestingly, the `cohort` object will make sure that you process every `S[i]` for every `P[j]` in the cohort.  If you leave something out, you get an exception.  If you accidently duplicate an (i,j) item, the library gives you an exception when you specify the plan.  This means you can tinker with execution order and splitting things up different ways, without mistakes.  If you've lost track, you can even ask which (i,j) is still needed.

To nibble away one chunk, you call something like:

    unique_ptr<plan_t> plan1= cohort->make_plan(range_of_i, range_of_j);

Each plan is a seprate object since it has its own result buffers, and they can be sent to different threads.
When the plan1 instance is destroyed (goes out of scope and not given to another function), the resources it is handling are considered done: the source blocks it has loaded can be forgotten, and the result buffers are combined with the proper `P[j]` blocks in progress.

The ECC code that executes the plan can access the various blocks:

    for (unsigned j : plan1->Parity_index_range()) {
        for (unsigned i : plan1->Source_index_range()) {
            block& y= plan1->Parity_buffer(j);
            const block& S= plan1->Source(i);
            ECC_block (y, S);  // XORs its own result onto what's already in y
            }
        }

Individual calls to `ECC_block` are efficient since the calls to `Parity_buffer` and `Source` just fetch pointers and the plan instance is keeping them all loaded.  The block object knows its own number, so they don't get passed separately.

    void ECC_block (block& y, const block& S)
    {
        uint32_t* dest= y->storage<uint32_t>;
        const uint32_t* src= S->storage<uint32_t>;
        const int words_in_block= S.blocksize()/sizeof<uint32_t>;
        for (wordnumber= 0; wordnumber<words_in_block>; ++wordnumber) {
            dest ^= calculateECC (y.index(), src.index(), *src);
            ++dest;
            ++src;
    }

This is only efficient if the `i` and `j` parameters to `calculateECC` are handled quickly.  If that is a large table, it should be computed once ahead of time and reused for every cohort.  If that table doesn't fit in memory easily, providing for an efficient plan mechanism for this too is another issue.

Note that the code excuting the plan needs to combine all the individual per-source-block results in its range into a single output buffer for each `j`.  The buffers are initially zeroed, so xoring each individual result into it works.  The cohort object then takes care of combining buffers from different plans to make the complete `P[j]`, even if the plans are being performed by different threads in parallel.

Finally, the complete `P[j]` is saved to its proper position in the file set, and its hash is supplied for other code to prepare the metadata.

## refinements

The call to `cohort->make_plan` will fail with an exception if it cannot allocate the needed resources.  Specifically, the number of source blocks mapped to virtual memory or prepared by combining small source blocks, and allocating memory for the output buffers.  Source blocks used by multiple plans are shared.

Other functions will be provided to determine if there are sufficient resources, or to allow the ranges of `i` and `j` to be automatically reduced to something that fits.


The example code shown above can also be once-written library code, if there is an ECC_algorithm object designed that efficiently remembers the pre-prepared parameter tables.  However, for efficiency the ECC algorithm code will probably contain the whole-block loop *internally* and only look up the parameters (based on i and j) once.

The code call an ECC object, from the example above, can be supplied as a simple function call of the `plan` instance.  So, planning code generates plan instances and dispatches them to different threads, and then each thread executes `myplan->generate(ECC_object);`.

# synposis of classes discussed

    class cohort_manager_t
        //is told about the source blocks and parameters
        //produces smart pointers to cohort objects.
        size_t cohort_count() const;
        // also how many stripes, etc. anything you might need to know.
        shared_ptr<cohort> get_cohort(size_t n);

The cohort objects don't need to be all populated, so this is not presented as a standard collection.  Rather, cohort objects can be generated as needed, and only retained internally if they have incomplete plans pending.

    class cohort
        // can tell you which blocks are part of it
        unique_ptr<plan_t> make_plan (index_range_t source_range, index_range_t parity_range);
            // use Boost or standard range-of-integers for those.
        // query what still needs to be done
        // other functions to make as large of a plan as can be had, or finding out how much memory is available.

    class plan_t
        index_range_t Source_index_range();
        index_range_t Parity_index_range();
        block& Parity_buffer(j);
        const block& Source(i);





