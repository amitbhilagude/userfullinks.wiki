1. Overview 
   1. Three Types
      1. MS Test
      2. NUnit
      3. xUnit
   2. All three test methods are good. They use different NuGet packages for Unit tests and Test adapters.
   3. Test Adapter is used for runtime test discovery. If you remove this package. No test will be shown in Test explorer.
2. MS Test
   1. Class Attribute: [TestClass]
   2. Initialise Test cases Method: [TestInitialize]
   3. Each Test case method: [TestMethod]
3. NUnit
   1. Class Attribute: [Test Fixture]
   2. Initialise Test cases Method: [SetUp]
   3. Each Test case method: [Test]
4. xUnit
   1. Class Attribute: No decoration
   2. Initialise Test cases Method: Replaced with the constructor of a class
   3. Each Test case method: [Fact]

 