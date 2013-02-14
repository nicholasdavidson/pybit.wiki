Advanced Build Environments and Suite/Arch Combinations..

On the Software Suites page, enter the name of a software suite, to add it to the database. Examples of suites include 'development' or 'chickpea'. One example of when you would need to add something to this list, is if you make a new release branch.

On the Architectures page, enter the name of a package architecture, to add it to the database. Examples of such architectures include 'i386'. One example of when you would need to add something to this list, is if a new platform becomes supported.

Also on this page, you can define Suite/Architectures relationships. Choose an existing arch to add to the list of supported ones for a particular software suite. i.e. you can say build "stable" on i386 and ARM, but build "devel" only on i386.

On the  Build Environments page, Enter the name of a build environment, to add it to the database. Examples of such environments include 'wheezy'.

Also on this page, you can define Environment / Suite Arch Mappings relationships. Choose an existing suitearch to add to the list of supported ones for a particular software suite. This allows you to say i.e "Always build development/i386 on Debian Squeeze".

If you do not specify a build environment, it will simply build by suite, depending on your schroot/sbuild config.