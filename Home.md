# Optimal Parameters based on Age:

This service provide a series of optimal parameter based on age and sex of a person. For an instance, it can be used for retrieving the optimal blood pressure for a male person who are 28 years old. This service exposes a series of method to read and update this parameters through a *SOAP* interface.

Look at: [https://service03-optimalparameters.herokuapp.com/ws/optimal_paramters?wsdl](https://service03-optimalparameters.herokuapp.com/ws/optimal_paramters?wsdl) for the WSDL document.

## API documentation:

- readOptimalParameters():

This method return a list of [Parameter](#parameter) objects which contains all the parameters available in the database.

***
- readOptimalParametersBySex(String **sex**):

This method returns a list of [Parameter](#parameter) object filtered by sex.

*Input parameters*:
- **sex**: The sex of the person, "M" for male of "F" for female.

***
- readOptimalParametersBySexAngAgeRange(String **sex**, int **ageFrom**, int **ageTo**)

This method returns a list of [Parameter](#parameter) object filtered by sex and a specific age range.

*Input parameters*:
- **sex**: The sex of the person, "M" for male of "F" for female.
- **ageFrom**: the age which the age range starts from;
- **ageTo**: the age which the age range stops.

***
- readOptimalParametersByAgeAndSex(int **age**, String **Sex**):

This method returns a list of [Parameter](#parameter) object filtered by sex and age.

*Input parameters*:
- **age**: the age for the filtering process. The service check in which age range this age falls and return the corresponding parameters.
- **sex**: The sex of the person, "M" for male of "F" for female.

***


- readOptimalParametersByNameAgeAndSex(int **age**, String **parameterName**, String **Sex**):

This method returns a list of [Parameter](#parameter) object filtered by sex, age and name of the parameter:

*Input parameters:*
- **age**: the age for the filtering process. The service check in which age range this age falls and return the corresponding parameters.
- **sex**: The sex of the person, "M" for male of "F" for female.
- **parameterName**: the name of the parameter, e.g. "steps".

***

- createParameter(Parameter **p**)

Save a new parameter into the database.

*Input parameters:*

- **p**: the parameter to save.

***

- updateParameter(Parameter **p**)

Update an already existing parameter

*Input parameters:*

- **p**: parameter to update.

***

- deleteParameter(long **paramterId**)

delete a parameter from database

*Input parameters:*

- **parameterId**: the id of the parameter to delete.

***

- readAgeRanges()

This methods return the list of [AgeRange](#agerange) object available in the database

***

- createAgeRange(AgeRange **ageRangeToSave**)

This method stores a new [AgeRange](#agerange) object in the database

*Input parameters:*

***

- updateAgeRange(AgeRange **ageRangeToUpdate**)

This method updates an already existing [AgeRange](#agerange) object

*Input parameters:*

- **ageRangeToUpdate**: AgeRange object which will be updated.

***

- deleteAgeRange(long **ageRangeId**)

Delete an [AgeRange](#agerange) object.

*Input parameters:*

- **ageRangeId**: the id of the object to delete.

***

## Object description:

- <a name="parameter"></a>**Parameter**:

This object represent an optimal parameter and contains:

- the id of the parameter;
- the name of the parameter;
- the optimal value for that parameter;
- the sex of person which the parameter refers;
- the [AgeRange](#agerange) of the parameter.


The *Parameters* object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.optimalparamters.myhealtylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0">

    <xs:element name="parameters" type="parameter"/>

    <xs:complexType name="parameter">
        <xs:sequence>
            <xs:element name="ageRange" type="ageRange" minOccurs="0"/>
            <xs:element name="idParameter" type="xs:long"/>
            <xs:element name="parameterName" type="xs:string" minOccurs="0"/>
            <xs:element name="sex" type="xs:string" minOccurs="0"/>
            <xs:element name="value" type="xs:double" minOccurs="0"/>
        </xs:sequence>
    </xs:complexType>

    <xs:complexType name="ageRange">
        <xs:sequence>
            <xs:element name="fromAge" type="xs:int" minOccurs="0"/>
            <xs:element name="idRange" type="xs:long"/>
            <xs:element name="toAge" type="xs:int" minOccurs="0"/>
        </xs:sequence>
    </xs:complexType>

</xs:schema>

```

***

- <a name="agerange"></a>**AgeRange**:

This object contain two integer one which indicates the age which the range start for and the age which the rage reach.

The *AgeRange* object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.optimalparamters.myhealtylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0">

    <xs:element name="ageRanges" type="ageRange"/>


    <xs:complexType name="ageRange">
        <xs:sequence>
            <xs:element name="fromAge" type="xs:int" minOccurs="0"/>
            <xs:element name="idRange" type="xs:long"/>
            <xs:element name="toAge" type="xs:int" minOccurs="0"/>
        </xs:sequence>
    </xs:complexType>

</xs:schema>

```

