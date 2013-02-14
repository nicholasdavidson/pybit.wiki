On the Software Suites page, enter the name of a software suite to add it to the database. Examples of suites include 'development' or 'chickpea'. One example of when you would need to add something to this list, is if you make a new release branch.

On the Architectures page, enter the name of a package architecture to add it to the database. Examples of such architectures include 'i386'. One example of when you would need to add something to this list, is if a new platform becomes supported.

Also on this page, you can define Suite/Architectures relationships and their weighting relative to other Suite/Arch combinations (for the same suite). Choose an existing architecture to add to the list of supported architectures for a particular software suite. i.e. you can say build 'stable' on 'i386' and 'ARM', but build 'development' only on 'i386'. The Suite/Architecture mapping with highest 'master_weight' value will determine the 'master' build for that particular 'suite'. 

On the  Build Environments page, enter the name of a build environment to add it to the database. Examples of such environments include 'squeeze' and 'wheezy'.

Also on this page, you can define Build Environment / Suite Arch relationships. Select an existing suitearch and build environment to create a mapping between them, i.e build 'development/i386' on 'squeeze'.

If you do not specify a build environment, it will simply build by suite, depending on your schroot/sbuild config.