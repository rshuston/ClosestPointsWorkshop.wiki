Welcome to the ClosestPointsWorkshop wiki!

This application was done as an experiment in illustrating how different algorithms of the "Closest Points" problem can be successfully test-driven. Four algorithms were selected:

1. Permutation Search - A purely naive matching of all permutations with ordering (even though ordering doesn't really matter). This solution is the easiest to test-drive without knowing any algorithm. The permutation search is O(n!).
2. Combination Search - A better naive matching of all combination regardless of ordering. This solution can be test-driven, provided the developer observes that the checking of points does not depend on order. The combination search is O(n!)/2 (i.e., "n choose 2").
3. Plane Sweep - An efficient matching of points where the points are ordered by their x position and then the plane is swept, looking for best matches in a sliding window whose size is based on the best match found so far. This solution can be test-driven provided the developer has worked out the algorithm a priori (i.e., the critical operations of the algorithm are test-driven, and then the integration of those operations is test-driven). This method is O(n log n).
4. Divide and Conquer - An efficient matching of points where the points are ordered by their x position and then recursively bisected into smaller regions until the point set is sufficiently small to easily search. This solution can be test-driven provided the developer has worked out the algorithm a priori (i.e., the critical operations of the algorithm are test-driven, and then the integration of those operations is test-driven). This method is O(n log n).

The performance of the Divide and Conquer algorithm is affected by the acceptable size of the "sufficiently small" point region that terminates the recursive bisection operation. The application allows for selecting 3-point, 5-point, and 7-point sizes as a means of comparing these performance differences.

The following diagram illustrates the architecture of the application:

[[https://github.com/rshuston/ClosestPointsWorkshop/blob/master/ProjectArtwork/Architecture.png]]

The cyan entities are the standard Mac OS X Cocoa components that are developed using Interface Builder, and the yellow entities are components that are developed using test-driven development methods. One key class that aids in connecting the two realms is the ViewControllerLogic class. Whereas the Cocoa MVC paradigm separates the UI operations from the data model operations, the additional "Logic" layer provides a well-defined bridge between the Interface-Builder-driven development of the Cocoa components and the test-driven development components of the application logic and operation.

The project also uses two frameworks that have been developed in support of test-driving macOS and iOS applications. The first, PDLToolBox, implements some key data structure classes that serve as building blocks for mocking and spying operations. The second, PDLTestBench, implements two classes that aid in creating fakes, mocks, spies, and stubs. The FuncPlayer class provides the ability to "play" predefined function responses. The FuncRecorder class provides the ability to "record" function invocations and return values. The PDLTestBench frameworks are used extensively by the ViewControllerLogicTests and DivideAndConquerSolverTests unit test classes.

An Xcode UI testing target was added to exercise the "number of points" drop down menu. Unfortunately, because the UI testing mechanism is a separate process from the application process, there's no way to expose application state in a manner similar to Xcode unit testing. Hence, the value of Xcode UI testing for this application is limited unless the application is reworked to communicate certain application state properties. Oh well, maybe someday...
