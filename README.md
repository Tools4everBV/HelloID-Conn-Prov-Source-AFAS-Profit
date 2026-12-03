| :warning: Warning                                                                                                                                                                                                                    |
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| The latest version of this connector uses employeeId (Medewerkernummer) as the ExternalId instead of personId (Persoonsnummer). **This can be a breaking change when updating from a previous version. Make sure to validate this!** |


| :information_source: Information                                                                                                                                                                                                                                                                                                                                                       |
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| This repository contains the connector and configuration code only. The implementer is responsible to acquire the connection details such as username, password, certificate, etc. You might even need to sign a contract or agreement with the supplier before implementing this connector. Please contact the client's application manager to coordinate the connector requirements. |

<p align="center">
  <img src="https://www.tools4ever.nl/wp-content/uploads/2024/08/Logo.png">
</p>

<!-- TABLE OF CONTENTS -->
## Table of Contents
- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
- [Getting Started](#getting-started)
  - [Connection settings](#connection-settings)
  - [Prerequisites](#prerequisites)
  - [Source](#source)
  - [Remarks](#remarks)
  - [Mappings](#mappings)
  - [Primary contract calculation](#primary-contract-calculation)
  - [Scope](#scope)
  - [Target](#target)
- [Getting help](#getting-help)
- [HelloID docs](#helloid-docs)


## Introduction
The interface to communicate with Profit is through a set of GetConnectors, which is component that allows the creation of custom views on the Profit data. GetConnectors are based on a pre-defined 'data collection', which is an existing view based on the data inside the Profit database. 

For this connector we have created a default set, which can be imported directly into the AFAS Profit environment.

<!-- GETTING STARTED -->
## Getting Started

By using this connector you will have the ability to retrieve employee and contract data from the AFAS Profit HR system.

Connecting to Profit is done using the app connector system with OAuth client credentials.
Please see the following pages from the AFAS Knowledge Base for more information.

[Create the APP connector](https://help.afas.nl/help/NL/SE/App_Apps_Custom_Add.htm)

[Manage the APP connector](https://help.afas.nl/help/NL/SE/App_Apps_Custom_Maint.htm)

[Configure OAuth on the APP connector](https://help.afas.nl/help/NL/SE/120718.htm#o136210)

### Connection settings

The following settings are required to connect to the API.

| Setting                                 | Description                                                                                                                                   | Mandatory |
|-----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| BaseUrl                                 | The URL to the AFAS environment REST services                                                                                                 | Yes       |
| ClientId                                | The OAuth client id of the AppConnector                                                                                                       | Yes       |
| ClientSecret                            | The OAuth client secret of the AppConnector                                                                                                   | Yes       |
| positionsAction                         | What to do with positions? Only use employments and skip positions (onlyEmployments) OR use positions and skip persons without (usePositions) | Yes       |
| excludePersonsWithoutContractsInHelloID | Exclude persons without contracts in HelloID                                                                                                  | No        |
| isDebug                                 | Toggle debug logging                                                                                                                          | No        |

### Prerequisites

- [ ] HelloID Provisioning agent (cloud or on-prem).
- [ ] Loaded and available AFAS GetConnectors.
- [ ] AFAS App Connector with access to the GetConnectors and associated views, configured for OAuth client credentials.
  - [ ] OAuth client id
  - [ ] OAuth client secret
  

### Source

The following GetConnectors are required by HelloID when the system is defined as source system: 

*	Tools4ever - HelloID - T4E_HelloID_Users_v2
*	Tools4ever - HelloID - T4E_HelloID_Employments_v2
*	Tools4ever - HelloID - T4E_HelloID_Positions_v2
*	Tools4ever - HelloID - T4E_HelloID_OrganizationalUnits_v2
*	Tools4ever - HelloID - T4E_HelloID_Groups_v2
*	Tools4ever - HelloID - T4E_HelloID_UserGroups_v2

### Target

When AFAS is also used as target system, the target connectors use their own GetConnectors. These are maintained in the target connector repositories:

*	Tools4ever - HelloID - T4E_HelloID_Target_Users: [HelloID-Conn-Prov-Target-AFAS-Profit-Users](https://github.com/Tools4everBV/HelloID-Conn-Prov-Target-AFAS-Profit-Users)
*	Tools4ever - HelloID - T4E_HelloID_Target_Employees: [HelloID-Conn-Prov-Target-AFAS-Profit-Employees](https://github.com/Tools4everBV/HelloID-Conn-Prov-Target-AFAS-Profit-Employees)

### Remarks
 - In view of GDPR, the persons private data, such as private email address and birthdate are not in the data collection by default. When needed for the implementation (e.g. for person aggregation), these properties will have to be added.
 - This connector only supports the use of either employments or positions, not a combination of both! So when using positions, all employees are required to have positions. for more information, please see the AFAS [documentation](https://help.afas.nl/help/nl/se/Hrm_Config_OrgCht_Format.htm#o46970:~:text=van%20de%20functieregel.-,Ontbrekende%20formatieregels,-Als%20je%20de).

### Mappings
A basic mapping is provided. Make sure to further customize these accordingly.
Please choose the default mappingset to use with the configured configuration.

### Primary contract calculation
For AFAS with `positionsAction = usePositions`, configure the primary contract calculation in HelloID with the following sort order:

| Field                                              | Direction  |
|----------------------------------------------------|------------|
| Details.FTE                                        | Descending |
| Details.HoursPerWeek                               | Descending |
| Details.Percentage (shown as Percentage in the UI) | Descending |
| Details.Sequence                                   | Descending |
| EndDate                                            | Descending |
| StartDate                                          | Ascending  |

Including `Details.Percentage` is required to match the intended primary contract selection for AFAS positions.

### Scope
The data collection retrieved by the set of GetConnector's is sufficient for HelloID to provision persons.
The data collection can be changed by the customer itself to meet their requirements.

| Connector                                             | Field               | Default filter            |
|-------------------------------------------------------|---------------------|---------------------------|
| __Tools4ever - HelloID - T4E_HelloID_Users_v2__       | contract start date | <[Vandaag + 3 maanden]    |
|                                                       | contract end date   | >[Vandaag - 3 maanden];[] |
| __Tools4ever - HelloID - T4E_HelloID_Employments_v2__ | contract start date | <[Vandaag + 3 maanden]    |
|                                                       | contract end date   | >[Vandaag - 3 maanden];[] |
|                                                       | function start date | <[Vandaag + 3 maanden]    |
|                                                       | function end date   | >[Vandaag - 3 maanden];[] |
|                                                       | type of employee    | !=N                       |
| __Tools4ever - HelloID - T4E_HelloID_Positions_v2__   | function start date | <[Vandaag + 3 maanden]    |
|                                                       | function end date   | >[Vandaag - 3 maanden];[] |
|                                                       | type of employee    | !=N                       |
| __Tools4ever - HelloID - T4E_HelloID_Groups_v2__      | group               | !=iedereen                |
|                                                       | blocked             | =N                        |
| __Tools4ever - HelloID - T4E_HelloID_UserGroups_v2__  | group               | !=iedereen                |
|                                                       | user                | ![]                       |
|                                                       | blocked_group       | =N                        |
|                                                       | blocked_user        | =N                        |

### Target

When the connector is defined as target system, only the following GetConnector is used by HelloID:

*	Tools4ever - HelloID - T4E_HelloID_Users_v2

In addition to use to the above get-connector, the connector also uses the following build-in Profit update-connectors:

*	knPerson
*	knUser

## Getting help
> _For more information on how to configure a HelloID PowerShell connector, please refer to our [documentation](https://docs.helloid.com/hc/en-us/articles/360012558020-Configure-a-custom-PowerShell-target-system) pages_

> _If you need help, feel free to ask questions on our [forum](https://forum.helloid.com)_

## HelloID docs
The official HelloID documentation can be found at: https://docs.helloid.com/
