This page will walk you through a brief introduction to the TURBO Graph Model, where you can start to create your own processes which will run against a Drivetrain repository. This tutorial assumes that the user has some basic understanding of how to work with RDF data and terminologies.

The first step is to clone the repo from the Github repository at `PennTURBO/Drivetrain`. You will need to install `SBT` to run the application. This is the Simple Build Tool for Scala and installation is platform dependent. Consult the [SBT documentation](https://www.scala-sbt.org/) for information.

After you have a clone on your local machine, navigate to the directory `drivetrain/ontologies/`. You should see a file there called `turbo_dataModel_file.ttl`. This file contains the instructions for the default data model. This graph model represented in TURTLE/RDF gives instructions for dynamically creating SPARQL statements which perform graph manipulations, each of which is considered a Drivetrain process. We are illustrating the capabilities of this approach with our specific patient-centric use case in mind. The default file includes the following processes:

```
turbo:TURBO_0010176 (Homo Sapiens Expansion)
turbo:TURBO_0010177 (Biobank Encounter Expansion)
turbo:TURBO_0010178 (Healthcare Encounter Expansion)
turbo:TURBO_0010182 (Biobank Encounter Entity Linking)
turbo:TURBO_0010183 (Healthcare Encounter Entity Linking)
turbo:TURBO_0010180 (Loss of Function Expansion)
```

For the purposes of this tutorial we will start with a fresh data model file and create a new mini process. This will allow you to become comfortable making changes and updates to the data model file. Create a blank file named `my_demo_dataModel.ttl` in the `ontologies` directory and update the `graphModelFile` field in your `turbo_properties.properties` file with this new name.

The Turbo Graph Model works hand in hand with the Turbo Ontology, which can be viewed [here](https://raw.githubusercontent.com/PennTURBO/Turbo-Ontology/master/ontologies/turbo_merged.owl). The TURBO Ontology is an application ontology based on OBO Foundry ontologies such as the Ontology for Biomedical Investigations but creates classes and properties to address project needs such as semantic expansion of data models. While programming the Graph Model you may reference classes or predicates which originate in the Turbo Ontology. The Graph Model in general does not define terms so you may have to cross-reference the Turbo Ontology to understand a concept.

We can start by defining a new process. Add the following lines to your blank file:
```
@prefix ontologies: <http://transformunify.org/ontologies/> .
@prefix pmbb: <http://www.itmat.upenn.edu/biobank/> .
@prefix efo: <http://www.ebi.ac.uk/efo/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

ontologies:myProcess1 rdfs:subClassOf ontologies:TURBO_0010178 ;
    ontologies:inputNamedGraph pmbb:expanded ;
    ontologies:outputNamedGraph pmbb:expanded ;
.
```
Here we are defining a new process `myProcess1` by declaring it a subclass of the Turbo Ontology's `'semantic expansion of data model' (ontologies:TURBO_0010178)` class. The line ```ontologies:inputNamedGraph pmbb:expanded ;``` tells the program to look in the graph `pmbb:expanded` for input triples and the next line specifies that the same graph will be used to create the output. Every process in the Graph Model should have inputs and outputs, and will create a SPARQL statement that has `INSERT` and `WHERE` blocks based on these inputs and outputs. The inputs represent the triples which will be included in the `Where` block of the statement and the outputs will be included in the `Insert` block.

Now we can add some inputs to `myProcess1`. But first we have to define the task that we want our process to carry out. Let's assume that we already have some data about Homo sapiens and their Healthcare encounters in the graph, which has been modeled according to the TURBO group standards. The Healthcare encounters may optionally have some data about height, weight, and BMI measurements. Now let's pretend that we'd like to assert that there are `Adipose tissue (obo:UBERON_0001013)` parts of those Homo sapiens who participate in at least one Healthcare encounter which includes a BMI measurement. There should be only one adipose tissue content to be measured per Homo sapiens, regardless of how many BMI measurements there are. And the adipose tissue node should be connected to every relevant BMI measurement.

***In reality, such a task would likely be accomplished by modifying an existing process, not making a new one. The purpose of making a new process in this case is just to demonstrate how to start from scratch.***

Add the following lines to the file to define the process input:
```
ontologies:homoSapiensToHealthcareEncounter
  a ontologies:ObjectConnectionToInstanceRecipe ;
  ontologies:requiredInputTo ontologies:myProcess1 ;
  ontologies:multiplicity <http://transformunify.org/ontologies/1-many> ;
  ontologies:object obo:OGMS_0000097 ;
  ontologies:predicate obo:RO_0000056 ;
  ontologies:subject obo:NCBITaxon_9606 ;
.

ontologies:healthcareEncounterToBMI
  a ontologies:ObjectConnectionToInstanceRecipe ;
  ontologies:requiredInputTo ontologies:myProcess1 ;
  ontologies:multiplicity <http://transformunify.org/ontologies/1-1> ;
  ontologies:object efo:EFO_0004340 ;
  ontologies:predicate obo:OBI_0000299 ;
  ontologies:subject obo:OGMS_0000097 ;
.
```

We'll briefly discuss what has happened here. We have declared two instances of `ontologies:ObjectConnectionToInstanceRecipe`. This class is a subclass of `ontologies:TurboGraphConnectionRecipe`. In this case the two connection recipes we have created as inputs to `ontologies:myProcess1` have object URIs that represent instance level data in the graph. If making a connection recipe with a static class as the object, use `ontologies:ObjectConnectionToClassRecipe`. If making a connection recipe with a literal value as the object, use `ontologies:DatatypeConnectionRecipe`. 

The `ontologies:subject`, `ontologies:predicate`, and `ontologies:object` fields represent classes which make up a specific triple pattern which we are looking for in the input graph, and should all be classes in the TURBO Ontology. `ontologies:subject` and `ontologies:object` represent instances of their declared type in the data. `ontologies:predicate` represents the relationship between the subject and object, and is not an instance.

By setting the two above connections as `requiredInputTo` our process, we are saying that we are looking for a Homo sapiens that has a healthcare encounter which has a BMI measurement. If we had instead used `ontologies:optionalInputTo` for `ontologies:healthcareEncounterToBMI`, we would then be looking for a Homo sapiens that has a healthcare encounter which may or may not additionally have BMI information.

The multiplicity field is important to declare when creating new connections. This information will be used by the Drivetrain Model Interpreter to figure out how to define any new nodes which are to be created as a result of this process. In this case, we have declared that a Homo sapiens may have multiple healthcare encounters. The use of `<http://transformunify.org/ontologies/1-many>` means that for this connection there may be many objects for each subject. The use of `<http://transformunify.org/ontologies/1-1>` for the healthcare encounter - BMI connection tells us that for each healthcare encounter there can only be one BMI measurement. However we can infer that the multiplicity between a Homo sapiens and a healthcare encounter BMI measurement is `<http://transformunify.org/ontologies/1-many>` (because a Homo sapiens can have multiple encounters which each can have a BMI). 

***You can also use `<http://transformunify.org/ontologies/many-1>` to declare that for a given connection there may be many subjects for each object.***

Now we can define what our output should look like. Add the following to your file:
```
ontologies:homoSapiensToAdipose
  a ontologies:ObjectConnectionToInstanceRecipe ;
  ontologies:multiplicity <http://transformunify.org/ontologies/1-1> ;
  ontologies:object obo:UBERON_0001013 ;
  ontologies:outputOf ontologies:myProcess1 ;
  ontologies:predicate obo:BFO_0000051 ;
  ontologies:subject obo:NCBITaxon_9606 ;
.

ontologies:bmiToAdipose
  a ontologies:ObjectConnectionToInstanceRecipe ;
  ontologies:multiplicity <http://transformunify.org/ontologies/many-1> ;
  ontologies:subject efo:EFO_0004340 ;
  ontologies:outputOf ontologies:myProcess1 ;
  ontologies:predicate obo:IAO_0000221 ;
  ontologies:object obo:UBERON_0001013 ;
.
```
Now we've defined two more connection recipes which are both `ontologies:outputOf` our process. Remember that the output of the process represents what will be created based on the input. So we have said that where there exists a Homo sapiens with a healthcare encounter that has a BMI measurement, create the relationship `hasPart (obo:BFO_0000051)` between the Homo sapiens and an adipose tissue node, and then connect the BMI measurement node to the new Adipose node via the `isQualityMeasurementOf (obo:IAO_0000221)` relationship.  

By setting the multiplicity of `ontologies:homoSapiensToAdipose` to `<http://transformunify.org/ontologies/1-1>`, we are enforcing that there will be only one Adipose Tissue content quality per Homo Sapiens, no matter how many BMI measurements there are. By setting the multiplicity of `ontologies:bmiToAdipose` to `<http://transformunify.org/ontologies/many-1>`, we're saying that there can be many BMI measurements which provide measurements of the single Adipose Tissue content quality.

Once you've defined your inputs and outputs, you can see what your process query looks like by running the following command in the SBT console:
`run printQuery http://transformunify.org/ontologies/myProcess1`

When you run this now, you should see the following output:
```
INSERT {
 GRAPH <http://www.itmat.upenn.edu/biobank/processes> {
<http://transformunify.org/ontologies/myProcess1> turbo:TURBO_0010184 ?EFO_0004340 .
<http://transformunify.org/ontologies/myProcess1> turbo:TURBO_0010184 ?UBERON_0001013 .
<http://transformunify.org/ontologies/myProcess1> turbo:TURBO_0010184 ?NCBITaxon_9606 .
<http://transformunify.org/ontologies/myProcess1> obo:OBI_0000293 ?NCBITaxon_9606 .
<http://transformunify.org/ontologies/myProcess1> obo:OBI_0000293 ?OGMS_0000097 .
<http://transformunify.org/ontologies/myProcess1> obo:OBI_0000293 ?EFO_0004340 .
}
GRAPH <http://www.itmat.upenn.edu/biobank/expanded> {
?EFO_0004340 <http://purl.obolibrary.org/obo/IAO_0000221> ?UBERON_0001013 .
?EFO_0004340 rdf:type <http://www.ebi.ac.uk/efo/EFO_0004340> .
?UBERON_0001013 rdf:type <http://purl.obolibrary.org/obo/UBERON_0001013> .
?NCBITaxon_9606 <http://purl.obolibrary.org/obo/BFO_0000051> ?UBERON_0001013 .
?NCBITaxon_9606 rdf:type <http://purl.obolibrary.org/obo/NCBITaxon_9606> .
}

}
WHERE {
 GRAPH <http://www.itmat.upenn.edu/biobank/expanded> {
?OGMS_0000097 <http://purl.obolibrary.org/obo/OBI_0000299> ?EFO_0004340 .
?OGMS_0000097 rdf:type <http://purl.obolibrary.org/obo/OGMS_0000097> .
?EFO_0004340 rdf:type <http://www.ebi.ac.uk/efo/EFO_0004340> .
?NCBITaxon_9606 <http://purl.obolibrary.org/obo/RO_0000056> ?OGMS_0000097 .
?NCBITaxon_9606 rdf:type <http://purl.obolibrary.org/obo/NCBITaxon_9606> .
}

BIND(uri(concat("http://www.itmat.upenn.edu/biobank/",
                 SHA256(CONCAT("?UBERON_0001013","858306d24cce49c3818e952551d113ce", str(?NCBITaxon_9606))))) AS ?UBERON_0001013)

}
```

Let's break this down step by step. The first part of the query is the `INSERT` block, and we are inserting into two different named graphs. The first named graph we insert into is `pmbb:processes`, where we insert the following:
```
<http://transformunify.org/ontologies/myProcess1> turbo:TURBO_0010184 ?EFO_0004340 .
<http://transformunify.org/ontologies/myProcess1> turbo:TURBO_0010184 ?UBERON_0001013 .
<http://transformunify.org/ontologies/myProcess1> turbo:TURBO_0010184 ?NCBITaxon_9606 .
<http://transformunify.org/ontologies/myProcess1> obo:OBI_0000293 ?NCBITaxon_9606 .
<http://transformunify.org/ontologies/myProcess1> obo:OBI_0000293 ?OGMS_0000097 .
<http://transformunify.org/ontologies/myProcess1> obo:OBI_0000293 ?EFO_0004340 .
```

The `pmbb:processes` graph is for storing information about each process that runs. In this case we state that our process `ontologies:myProcess1` has some inputs specified by `obo:OBI_0000293`, and some outputs specified by `turbo:TURBO_0010184`. The inputs to the process are `HomoSapiens(obo:NCBITaxon_9606)`, `HealthcareEncounter(obo:OGMS_0000097)`, and `BMI(obo:EFO_0004340)`. `HomoSapiens` and `BMI` are also outputs of the process because there is at least one new triple written about them. We additionally include `AdiposeTissue(obo:UBERON_0001013)` as an output.

The next part of the `INSERT` block is inserting to graph `pmbb:expanded`, our target output graph as specified by the triple `ontologies:myProcess1 ontologies:outputNamedGraph pmbb:expanded .` We insert the following:
```
?EFO_0004340 <http://purl.obolibrary.org/obo/IAO_0000221> ?UBERON_0001013 .
?EFO_0004340 rdf:type <http://www.ebi.ac.uk/efo/EFO_0004340> .
?UBERON_0001013 rdf:type <http://purl.obolibrary.org/obo/UBERON_0001013> .
?NCBITaxon_9606 <http://purl.obolibrary.org/obo/BFO_0000051> ?UBERON_0001013 .
?NCBITaxon_9606 rdf:type <http://purl.obolibrary.org/obo/NCBITaxon_9606> .
```

This is the new pattern which we have specified as outputs of our process. We can see that variables have been created for each of the output classes, and that their types are asserted. In some cases asserting the type of the variable may be redundant if this element already exists in the graph, such as in this case with `BMI(obo:EFO_0004340)` and `HomoSapiens(obo:NCBITaxon_9606)`.

Next we have the `WHERE` block which reads from our specified `ontologies:inputNamedGraph` and includes what we specified as inputs to our process:
```
?OGMS_0000097 <http://purl.obolibrary.org/obo/OBI_0000299> ?EFO_0004340 .
?OGMS_0000097 rdf:type <http://purl.obolibrary.org/obo/OGMS_0000097> .
?EFO_0004340 rdf:type <http://www.ebi.ac.uk/efo/EFO_0004340> .
?NCBITaxon_9606 <http://purl.obolibrary.org/obo/RO_0000056> ?OGMS_0000097 .
?NCBITaxon_9606 rdf:type <http://purl.obolibrary.org/obo/NCBITaxon_9606> .
```

Once again we can observe that each class which we mentioned as an input has been converted into a variable and has its type asserted. Because everything we stated here was `ontologies:requiredInputTo` our process, none of the triples are wrapped in `OPTIONAL` blocks. The variables `?EFO_0004340` and `?NCBITaxon_9606` appear both here and in our `INSERT` clause. They are bound here during the pattern match stage and retain their values during the insertion stage. 

However, this leaves us with one variable which exists in the `INSERT` block which is not present in the `WHERE` block: the Adipose Tissue variable `?UBERON_0001013`, which represents an element which is not pre-existing in the graph. Fortunately the program understands that it has to create this, and does so with a `BIND` statement:

```
BIND(uri(concat("http://www.itmat.upenn.edu/biobank/",
                 SHA256(CONCAT("?UBERON_0001013","858306d24cce49c3818e952551d113ce", str(?NCBITaxon_9606))))) AS ?UBERON_0001013)
```

The URI for the new Adipose Tissue node is created based on a formula which includes taking the `SHA256` hash of the concatenation of several strings. `"?UBERON_0001013"` is included to make sure that the new URI is unique based on its type. `"858306d24cce49c3818e952551d113ce"` is a randomly generated UUID which will change each time Drivetrain generates this query. `str(?NCBITaxon_9606)` is the most interesting aspect: this includes the string value of the URI for a given `HomoSapiens` to which we want to attach this `AdiposeTissue`. The program understands that the multiplicity of the newly created `AdiposeTissue` must be tied to the multiplicity of `HomoSapiens` due to the multiplicity of `1-1` which has been declared between these two types.

Graph model topics not (yet) covered in this tutorial:
```
How to delete a connection
Using optional groups
Using minus groups
Using contexts
Specifying custom named graphs for inputs/outputs
Declaring custom Sparql Bind rules
Declaring dependencies
Working with singletons and superSingletons
Graph Model Validation (new feature, not yet complete)
```