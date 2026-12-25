# CodeWar

Collection of 14 Kotlin solutions to Codewars programming katas, each paired with TestNG unit tests in an IntelliJ IDEA module.

## Features

- 10 katas in `src/june_2024/fifth/`: Century From Year, Growth of a Population, List Filtering, Parse Int From Char Problem, Predict Your Age, Roman Numerals Decoder, Smallest Integer Finder, String to Number, Twice as Old, and Vowel Count.
- 4 katas in `src/june_2024/sixth/`: Bouncing Balls, Consecutive Strings, Get the Middle Character, and Mumbling.
- Inline TestNG `@Test` classes in every solution file.

## Tech Stack

- Language: Kotlin (`KotlinJavaRuntime` configured in `CodeWar.iml`)
- Testing: TestNG `7.1.0` (with JCommander `1.72`, Guice `4.1.0`, Guava `19.0`, SnakeYAML `1.21` referenced in `CodeWar.iml`)

## Project Structure

```text
CodeWar/
├── CodeWar.iml
└── src/
    └── june_2024/
        ├── fifth/
        │   ├── CenturyFromYear.kt
        │   ├── GrowthPopulation.kt
        │   ├── ListFiltering.kt
        │   ├── ParseIntCharProblem.kt
        │   ├── PredictYourAge.kt
        │   ├── RomanNumeralsDecoder.kt
        │   ├── SmallestIntegerFinder.kt
        │   ├── StringToNumber.kt
        │   ├── TwiceAsOld.kt
        │   └── VowelCount.kt
        └── sixth/
            ├── BouncingBalls.kt
            ├── ConsecutiveStrings.kt
            ├── GetMiddleCharacter.kt
            └── Mumbling.kt
```

## Requirements

- JDK and Kotlin runtime
- IntelliJ IDEA (with TestNG `7.1.0` available in the local Maven repository, as referenced by `CodeWar.iml`)

## Getting Started

```bash
git clone https://github.com/apriega77/CodeWar.git
```

Open the `CodeWar` directory in IntelliJ IDEA, ensure the project SDK and `KotlinJavaRuntime` library are configured, and run any test class directly from the editor.

## Testing

Each `.kt` file under `src/june_2024/fifth/` and `src/june_2024/sixth/` defines a TestNG test class (such as `CenturyFromYearTest` and `BouncingBallTest`) that can be executed via the IntelliJ IDEA TestNG runner.

## Status

Standalone IntelliJ IDEA module (`CodeWar.iml`) without a Gradle or Maven build script.
