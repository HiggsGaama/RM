---
layout: default
title: Day 22 - xUnit Test Harness with Moq & FluentAssertions
---

[Index](index.md) | [Previous](day-21.md) | [Next](day-23.md)

# Day 22: xUnit Test Harness with Moq & FluentAssertions

In mission-critical cloud platform engineering, untracked bugs in governance or automated remediation services can trigger catastrophic cascading outages or delete production data. A robust automated test harness is the foundational safety net of high-velocity engineering teams.

Today's drill establishes a modern, enterprise-grade test harness in .NET 8 using **xUnit**, **Moq**, and **FluentAssertions**. We examine test execution lifecycles, dynamic proxy generation for interface mocking, and expressive fluent assertions that turn failing CI/CD builds into actionable diagnostic reports.

---

## 1. First-Principles Concept Breakdown

### The Test Pyramid in Cloud Microservices
Enterprise platform testing follows a strict distribution:
1. **Unit Tests (70–80%)**: In-memory, sub-millisecond tests verifying isolated business rules and domain logic. All external I/O (cloud SDKs, databases, network sockets) is completely replaced with test doubles (mocks/stubs).
2. **Integration Tests (15–20%)**: Testing the interaction between application code and in-memory test hosts (`WebApplicationFactory`) or localized test containers (e.g. Azurite, Testcontainers).
3. **End-to-End (E2E) Tests (5–10%)**: Deployed sanity tests validating live cloud permissions and infrastructure.

```
       / \
      / E2E \       (Slow, Expensive, Live Cloud Sandbox)
     /-------\
    /  Integ  \     (WebApplicationFactory, In-Memory Pipelines)
   /-----------\
  /    Unit     \   (xUnit + Moq + FluentAssertions: < 10ms per test)
 /---------------\
```

### xUnit Execution Lifecycle: Isolation by Default
Unlike NUnit or MSTest, xUnit enforces **per-test class instantiation**:
- If a test class has 5 test methods, xUnit instantiates the test class **5 separate times**.
- Each test runs with its own fresh instance fields, preventing dirty shared state and eliminating race conditions when running tests in parallel across multiple CPU cores.
- **Fixtures (`IClassFixture<T>`)**: Used only when expensive initialization (such as starting an in-memory database or Docker container) must be shared across multiple tests in a single class.

### Dynamic Proxies in `Moq`
When you write `var mock = new Mock<ICloudWasteAuditorService>()`:
- Moq uses **Castle DynamicProxy** at runtime to emit a new in-memory assembly and generate a dynamic type implementing the interface.
- Method calls (`mock.Setup(x => x.AuditAsync(...))`) record expectations into an internal dictionary.
- During test verification, `mock.Verify(x => x.AuditAsync(...), Times.Once())` walks invocation history to guarantee the code executed as expected.

### FluentAssertions vs. Traditional Asserts
Traditional assertions (`Assert.Equal(expected, actual)`) produce cryptic, unhelpful failure logs in CI/CD pipelines:
```text
Assert.Equal() Failure
Expected: 2
Actual:   1
```
`FluentAssertions` decomposes object graphs and yields human-readable failure diagnostics:
```text
Expected report.OrphanedDisks to have 2 item(s), but found 1:
  - Found: DiskId "/subscriptions/.../disks/disk-01"
  - Missing expected disk with SkuTier "Premium_LRS"
```

---

## 2. Hands-On Lab: Building the xUnit Test Project

We will scaffold a standalone xUnit test project in .NET 8, wire `Moq` and `FluentAssertions`, and write parameterized unit tests validating cloud governance calculations.

### Step 1: Scaffold Test Project & Add Dependencies
```bash
dotnet new xunit -n Day22_TestHarness
cd Day22_TestHarness
dotnet add package Moq --version 4.20.70
dotnet add package FluentAssertions --version 6.12.0
```

### Step 2: Implement Domain Logic to Test
Create `CostCalculator.cs`:

```csharp
using System;

namespace Day22_TestHarness;

public interface IStoragePricingProvider
{
    decimal GetPricePerGb(string skuTier);
}

public class CloudWasteCalculator
{
    private readonly IStoragePricingProvider _pricingProvider;

    public CloudWasteCalculator(IStoragePricingProvider pricingProvider)
    {
        _pricingProvider = pricingProvider;
    }

    public decimal CalculateMonthlyDiskWaste(string skuTier, int sizeGb)
    {
        if (sizeGb <= 0)
        {
            throw new ArgumentOutOfRangeException(nameof(sizeGb), "Disk size must be greater than zero.");
        }

        decimal rate = _pricingProvider.GetPricePerGb(skuTier);
        return sizeGb * rate;
    }
}
```

### Step 3: Implement Unit Tests with Moq & FluentAssertions
Create `CloudWasteCalculatorTests.cs`:

```csharp
using System;
using FluentAssertions;
using Moq;
using Xunit;

namespace Day22_TestHarness;

public class CloudWasteCalculatorTests
{
    private readonly Mock<IStoragePricingProvider> _mockPricing;
    private readonly CloudWasteCalculator _sut; // System Under Test

    public CloudWasteCalculatorTests()
    {
        // Fresh instances created for EVERY test method!
        _mockPricing = new Mock<IStoragePricingProvider>(MockBehavior.Strict);
        _sut = new CloudWasteCalculator(_mockPricing.Object);
    }

    [Fact]
    public void CalculateMonthlyDiskWaste_WithValidInputs_ReturnsExpectedCost()
    {
        // 1. Arrange
        const string sku = "Premium_LRS";
        const int sizeGb = 1024;
        const decimal pricePerGb = 0.135m;
        const decimal expectedCost = 138.24m;

        _mockPricing
            .Setup(p => p.GetPricePerGb(sku))
            .Returns(pricePerGb);

        // 2. Act
        decimal actualCost = _sut.CalculateMonthlyDiskWaste(sku, sizeGb);

        // 3. Assert (FluentAssertions)
        actualCost.Should().Be(expectedCost, "because 1024 GB at $0.135/GB equals $138.24");

        // Verify mock invocation
        _mockPricing.Verify(p => p.GetPricePerGb(sku), Times.Once());
    }

    [Theory]
    [InlineData("Standard_LRS", 100, 0.05, 5.00)]
    [InlineData("StandardSSD_LRS", 250, 0.08, 20.00)]
    [InlineData("UltraSSD_LRS", 500, 0.20, 100.00)]
    public void CalculateMonthlyDiskWaste_ParameterizedTiers_ComputesAccurateCost(
        string sku, int sizeGb, decimal rate, decimal expected)
    {
        // Arrange
        _mockPricing.Setup(p => p.GetPricePerGb(sku)).Returns(rate);

        // Act
        decimal result = _sut.CalculateMonthlyDiskWaste(sku, sizeGb);

        // Assert
        result.Should().Be(expected);
        _mockPricing.Verify(p => p.GetPricePerGb(sku), Times.Once());
    }

    [Fact]
    public void CalculateMonthlyDiskWaste_WhenSizeIsZeroOrNegative_ThrowsArgumentOutOfRangeException()
    {
        // Act
        Action act = () => _sut.CalculateMonthlyDiskWaste("Premium_LRS", -50);

        // Assert
        act.Should().Throw<ArgumentOutOfRangeException>()
            .WithMessage("*Disk size must be greater than zero.*")
            .And.ParamName.Should().Be("sizeGb");

        // Verify that pricing provider was NEVER called due to early validation!
        _mockPricing.Verify(p => p.GetPricePerGb(It.IsAny<string>()), Times.Never());
    }
}
```

### Step 4: Run the Tests via CLI
Execute `dotnet test` in your shell:

```bash
dotnet test
```

### Expected Output
```text
  Determining projects to restore...
  All projects are up-to-date for restore.
  Day22_TestHarness -> C:\...\Day22_TestHarness\bin\Debug\net8.0\Day22_TestHarness.dll
Test run for C:\...\Day22_TestHarness\bin\Debug\net8.0\Day22_TestHarness.dll (.NETCoreApp,Version=v8.0)
Microsoft (R) Test Execution Command Line Tool Version 17.8.0

Starting test execution, please wait...
A total of 1 test files matched the specified pattern.

Passed!  - Failed:     0, Passed:     5, Skipped:     0, Total:     5, Duration: 82 ms
```

---

## 3. Verification Checklist
- [ ] Understand why xUnit instantiates the test class once per test method.
- [ ] Configure `Moq` with `MockBehavior.Strict` to fail fast on unexpected calls.
- [ ] Use `FluentAssertions` methods (`Should().Be()`, `Should().Throw<T>()`) for clean test diagnostics.
- [ ] Verify mock invocation counts using `Verify(..., Times.Once())` and `Verify(..., Times.Never())`.

---

[Index](index.md) | [Previous](day-21.md) | [Next](day-23.md)
