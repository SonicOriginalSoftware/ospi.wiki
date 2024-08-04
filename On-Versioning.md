# Versions

There are already effective instances of versioning without implying some sort of compatibility between versions: Google Play Apps, Apple App Store Apps, Windows OS Builds, etc. Each of these, in effect, express a "version" as simply a monotonically increasing integer.

This integer defines the compatibility interface. Since compatibility is a concern of the consumers of the programming interface, whether that be other software, or users (i.e. humans), while it is important to express compatibility to those consumers, ultimately, the producer is not the entity that can determine if every part of a change of its specification will break the expected behavior of every consumer.

As such, the responsibility of determining compatible versions rests on the consumer. And if that consumer is a middle-entity between the producer and the end-user (i.e. a human), and that end-user relies on that specification to operate on the middle-entity consumer, it is the responsibility of the middle-entity to report that compatible version range to the user so they can modify their system as necessary to support the compatible ranges needed by them.

Fortunately, if versions are simple integers, that means reporting compatible versions is as simple as expressing integers in a list, a range, or some variation thereof. No more "semantic" constructs that need to adhere to some arbitrary definition of what "breaking" is.

If a version is outside the range of compatibility between two consumers of a programming interface, it does not fall on some procedure of maintaining multiple versions of that consumer alongside one another. Instead, it means there is simply irreconcilable differences between those two consumers. The correct solution is for both consumers to update their work to conform to an acceptable version range.

Which brings us to

# Acceptable Version and Version Ranges

The only real acceptable version range is whatever is the latest stable version offered by the producer.

In practice, this is infeasible due to the necessary time lag of consumers to adopt upstream modifications (by integrating and testing them).

Note that this is not providing an excuse for consumers to lag behind versions of their upstream producers. It is rather condemning that expressing a compatibility range of the consumer that is more than at most 2 versions behind the latest upstream producer is a mark of unmaintained software. Unmaintained software means vulnerable software, and vulnerable software means unhappy humans.

**Stop making humans unhappy by not practicing good versioning.**