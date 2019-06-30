# EVBG-POC-XAM

## Tests

Je runt de tests door het project te openen in en op EVBGPOC.UnitTests -> Run Tests uit te voeren.
Dit zorgt er voor dat alle tests uitgevoerd worden met xUnit

## Requirements

|Wat|Versie|
|---|---|
| .NET Core | 2.2.3 |
| iPhone X - iOS  | 12.2 |
| Google Pixel II | API level 27 |

## CI

Als continuous integration gebruik ik Bitrise. Dit is een tool om simpel je Xamarin project te testen en te valideren of hij aan alle voorwaarden voordoet.

* bitrise.io heeft een trigger op de github library op de master branch
* bitrise.io installeren/restoren van alle NUGET packages
* bitrise.io alle tests uitvoeren
* bitrise.io vervolgens fastlane.tools automation uitvoeren
* bitrise.io stuurt mij direct een mail over de status van de build (geslaagd/niet geslaagd)

## Adviesrapport

[Adviesrapport](https://www.icloud.com/iclouddrive/0ND0Oc-IvjsQz-nRyDUqu4SJA#Adviesrapport)
 