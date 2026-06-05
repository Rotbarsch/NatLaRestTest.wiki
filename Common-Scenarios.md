# Stop tests from running in parallel

Depending on your use-case (and underlying test framework), you might want to ensure tests are run sequentially instead of in parallel. You can achieve this by adding a file `Assembly.cs` somewhere in your test project. Its contents depend on the used framework.

## MSTest
`using Microsoft.VisualStudio.TestTools.UnitTesting;`
`[assembly: DoNotParallelize]`

## NUnit
`using NUnit.Framework;                                                                                           `
`[assembly: NonParallelizable]  `

## xUnit
`using Xunit;`
`[assembly: CollectionBehavior(DisableTestParallelization = true)]`