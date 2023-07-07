# Quark User Interface Creation Kit

Quick is a toolkit that is designed for creating user interfaces.  Its use of [Qonfig](https://github.com/Updownquark/Qommons/wiki/Qonfig) and [[Expresso|Expresso]] APIs make it extremely quick, easy, and intuitive to create complicated user interfaces with many responsive, interacting widgets.

## Stages
Quick is designed in a series of stages.
| Layer Name | Input | Output | Exception(s) |
| ------------- | ------ | ------- | -------------- |
| [XML Parsing](#XML-Parsing) | Binary or Text stream | StrictXmlReader | IOException, TextParseException |
| [Qonfig Parsing](#Qonfig-Parsing) | StrictXmlReader | QonfigDocument | QonfigParseException | 
| [Qonfig Interpretation](#Qonfig-Interpretation) | QonfigDocument | ExElement.Def | QonfigInterpretationException | 
| [Expresso/Quick Interpretation](#Expresso-Quick-Interpretation) | ExElement.Def | ExElement.Interpreted | ExpressoInterpretationException | 
| [Instantiation](#Instantiation) | ExElement.Interpreted | ExElement | ModelInstantiationException |
| [Rendering](#Rendering) | ExElement | Rendered and displayed UI | | 

### XML Parsing
Parses XML from a stream, validating only XML syntax

### Qonfig Parsing
Validates the XML with Qonfig and produces a Qonfig-structured document that can be easily processed.

### Qonfig Interpretation
Interprets the Qonfig document to produce an element definition.  Expressions are parsed for syntax only.  No type information is inferred and no reflection done.  The output of this stage corresponds to the first layer of the [[Expresso|Expresso]] API.

### Expresso/Quick Interpretation
All the piping for the data flow is put together.  Types are resolved, reflection is performed. The final result is capable of producing the structure that will be used in the application, but contains no model value instances.  Hence multiple calls to the Instantiation method on a single Interpreted instance with independent inputs will produce independent copies.  The output of this stage corresponds to the second layer of the Expresso API.

### Instantiation
Produces the structure that will actually be used in the application.  This structure contains all the values linked together and initialized correctly.  It can be used to power a service or further interpreted to construct some other observable structure or user interface.  The output of this stage corresponds to the third layer of the Expresso API.

### Rendering
Interprets the structure into a user interface, using all the observable values, collections, etc. as models to the various widgets.
