# Watchr Manual

**Manual by [Elliott Ridgway](mailto:emridgw@sandia.gov)**

## Introduction to Watchr

1. [**What is Watchr?**](https://github.com/sandialabs/watchr-core/wiki/Intro#what-is-watchr)
2. [**Some example use cases for Watchr**](https://github.com/sandialabs/watchr-core/wiki/Intro#use-cases)
3. [**What are Watchr's features?**](https://github.com/sandialabs/watchr-core/wiki/Intro#features) 
4. [**What is Watchr compatible with?**](https://github.com/sandialabs/watchr-core/wiki/Intro#compatibility) 
5. [**How can I build Watchr?**](https://github.com/sandialabs/watchr-core/wiki/Intro#build-steps)

## Configuration Documentation

Watchr uses a single JSON configuration file to drive all of its operations.  This configuration file is responsible for everything from parsing your data files to generating graphs.

1. [**plots**](https://github.com/sandialabs/watchr-core/wiki/Configuration---plots)
    1. [**files**](https://github.com/sandialabs/watchr-core/wiki/Configuration---files)
    2. [**categories**](https://github.com/sandialabs/watchr-core/wiki/Configuration---categories)
    3. [**plot**](https://github.com/sandialabs/watchr-core/wiki/Configuration---plot)
        1. [**dataLines**](https://github.com/sandialabs/watchr-core/wiki/Configuration---dataLines)
            1. [**x/y extractors**](https://github.com/sandialabs/watchr-core/wiki/Configuration---extractor)
                1. [**strategy**](https://github.com/sandialabs/watchr-core/wiki/Configuration---strategy)
            2. [**derivativeLines**](https://github.com/sandialabs/watchr-core/wiki/Configuration---derivativeLines)
            3. [**metadata**](https://github.com/sandialabs/watchr-core/wiki/Configuration---metadata)
                1. [**extractor**](https://github.com/sandialabs/watchr-core/wiki/Configuration---extractor)
                    1. [**strategy**](https://github.com/sandialabs/watchr-core/wiki/Configuration---strategy) 
        2. [**rules**](https://github.com/sandialabs/watchr-core/wiki/Configuration---rules)
        3. [**autoname**](https://github.com/sandialabs/watchr-core/wiki/Configuration---autoname)
        4. [**filter**](https://github.com/sandialabs/watchr-core/wiki/Configuration---filter)
        5. [**fileFilter**](https://github.com/sandialabs/watchr-core/wiki/Configuration---fileFilter)        
2. [**graphDisplay**](https://github.com/sandialabs/watchr-core/wiki/Configuration---graphDisplay)

## Configuration Examples

### Getting Started

1. **Hello World Example** : [**JSON**](https://github.com/sandialabs/watchr-core/wiki/Example:--Hello-World)
2. **Scatter Plot Example** : [**XML**](https://github.com/sandialabs/watchr-core/wiki/Example:--Scatter-Plot)

### Topics

1. **Categories Example** : [**XML**](https://github.com/sandialabs/watchr-core/wiki/Example:--Categories)
2. **Child Graph Example** : [**XML**](https://github.com/sandialabs/watchr-core/wiki/Example:--Child-Graph-Example)
3. **Derivative Line Example** : [**JSON**](https://github.com/sandialabs/watchr-core/wiki/Example:--Derivate-Line-Example)
4. **File Filter Example** : [**JSON**](https://github.com/sandialabs/watchr-core/wiki/Example:--File-Filter-Example)
5. **Legend Example** : [**JSON**](https://github.com/sandialabs/watchr-core/wiki/Example:--Legend-Example)
6. **Metadata Example**: [**XML**](https://github.com/sandialabs/watchr-core/wiki/Example:--Metadata-Example)
7. **Point Filter Example**: [**JSON**](https://github.com/sandialabs/watchr-core/wiki/Example:--Point-Filter-Example)
8. **Rule Example** : [**JSON**](https://github.com/sandialabs/watchr-core/wiki/Example:--Rule-Example)
9. **Template Example** : [**XML**](https://github.com/sandialabs/watchr-core/wiki/Example:--Template-Example)

## Other

- [**Rule Expression Glossary**](https://github.com/sandialabs/watchr-core/wiki/Configuration---Rule-Expression-Glossary)
- [**Special JSON Array Syntax**](https://github.com/sandialabs/watchr-core/wiki/Configuration---jsonArrays)
- [**Templates**](https://github.com/sandialabs/watchr-core/wiki/Configuration---templates)

## Source Code

* **watchr-core** : [**Github**](https://github.com/sandialabs/watchr-core)
* **watchr-jenkins** : [**Github**](https://github.com/sandialabs/watchr-jenkins)