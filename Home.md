This project is for software to provide redundant information to store along with the original files, and recover damage using that redundancy.  The name comes from the existing [Parchive](https://en.wikipedia.org/wiki/Parchive) tools, which are called par (originally), par2 (current), and there is already a par3 project under way.

I'm inspired by those, and rather than picking some digit or another variation on the name, chose N because it is designed to be open ended.  It can be improved incrementally, without having to rework irrelevant parts of the program, and maintain backward compatibility.  So it's not just 3′, but 4, 4.1, and so on moving forward.  Keeping the *par* in the name conveys what it is for by relationship to the older programs.

The [[purpose]] of this project is to provide a well-engineered specification and design document, and a sample portable code base.  It should be well-engineered and peer reviewed, even if the people interested in implementing it are not professional software engineers.  The ideas, specifications, requirements, and eventually design details and gotchas to watch out for in implementing, can all be hashed out by a larger community.  Working from a detailed design also means that different people can work on different parts, and completely different implementations can be produced that are properly compatible.

***

The first thing to understand is exactly what problem is being solved.  Not program features necessarily, but what can it be used for?  This is why Par2 runs into problems with scalability and ease of use with things it ought to be able to do but wasn't considered at the time it was built.  See [[Goals]] for full detail and discussion.

See [[Overall File Format]] for a top-down view of the data structures.

See [[Block Nomenclature]] for terminology and discussion concerning blocks.