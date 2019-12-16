See the README.md file for usage.

Currently this framework is simply a handy base class and factory for building typed POCO classes for the BizTalk BAM API.  Simply inherit ActivityBase and define your properties.

# BAM Methods
You'll be mostly interested in one of these methods once you've created your child class:

* BeginActivity()
* CommitActivity()
* EnableContinuation(string)
* EndActivity()

And maybe:
* AddReferenceToAnotherActivity(string, string)
* AddCustomReference(string, string, string)
* AddCustomReference(string string, string, string)

Get the code or the DLLs and try it out.

You may recognise the method names from the GenerateTypedBamApi outputs - I've tried to keep this broadly compatible with the method names for quickly moving between the two.

The major difference is this is a manual framework that uses inheritance, where the GeneratedTypedBamApi tool creates standalone code-heavy classes.  With this framework you can produce more streamlined classes, and it is possible to generate test cases.  YMMV, use whichever is more appropriate.

# Testing Activities
As this library uses IEventStreamMediator to wrap up the BizTalk EventStream object, you can build your own stub class that extends EventStream and have it do whatever you like without touching any actual BAM databases - useful for CI tests.

# Code generation
I'd like to add this next, maybe through a T4 template or something.