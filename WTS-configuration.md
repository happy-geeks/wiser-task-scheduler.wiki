# Introduction
The configuration of a WTS service is written in **XML** (not JSON). The configuration file consists of a `configuration` object, which has one or multiple `runscheme` objects to determine when the actions are executed.

# Configuration object
The `Configuration` object is the basis for performing actions through the WTS. It contains the general data and specifies all actions to be performed. For developers: the configuration is loaded into the ConfigurationModel.

## Properties of the Configuration object
