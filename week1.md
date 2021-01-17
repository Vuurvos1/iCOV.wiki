# Week 1: Exploring the data

## iCov

iCov (infobox for Crimineel en Onverklaarbaar Vermogen) has a partnership with various government organizations to trace unlawful obtained assets so they can be confiscated and returned. They do this by providing different types of data reports:

### iCov Rapportage Relaties (iRR):

This visualization shows all formal relations that a person is in contact with. They can look multiple "layers" deep into a persons network each layer being a connection of an earlier connection. This visualization helps to indicate the direction in which further investigations should be conducted to uncover or disprove suspicions.

### iCov Rapportage Vermogen en Inkomen (iRVI)

An overview of the financial situation of a person and or company, It can show how this came about.

### iCov rapportage thema (iRT)

Reports on various themes such as money laundering. This service is currently on hold

## Debrief

Make sure that partners can analyze the relationship scan with as little time and effort as possible. This means we have to look at how to make the current solution better or think of something new. The new solution must be user-friendly and interactive.

## the Dataset

During a first look of the datasets in Excel, it looked like quite the mess and something hard to wrap my head around. There was a lot of data spread out into 3 datasets that then would be linked together in some way.

To try and get a better idea of the dataset I converted it to JSON for better readability. Doing this should also help in a latter stage since JSON works a lot better in combination with JavaScript than XML.

### First data insights

The given datasets already contain processed data, instead of separate datasets from the different government agencies they are already combined.

Since there is no documentation for how the dataset is structured and how it should be used, it sometimes is hard to understand what certain values or keys mean.

#### Nodes

This dataset contains all information for the nodes/data points. Some interesting data from the dataset:

- **Address properties**

  - City
  - Country
  - From Date
  - To Date
  - Postal code
  - Street address

- **Person properties**

  - First name
  - Last name
  - Date of birth
  - Sex

#### Edges

Contains data which nodes from the _Nodes_ dataset should be connected, this can be done using the `ToNodeKey` value.

#### ANB

This dataset contains most of the data from the _Edges_ dataset but is structured in a different way

### Linking data

I should be able to link the different dataset files based on certain values inside each dataset for example these 3 variables can be found in all 3 of the datasets:

- ANB dataset: `-Value`
- Edges dataset: `ToNodeKey`
- Nodes dataset: `Key`
