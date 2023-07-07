# Expresso

## Expresso is a toolkit for creating expressions that produce Observable outputs from Observable inputs.  See [[Observables|Observables]] for more information on Observables in general.

The focus of the Expresso API is the ObservableExpression structure.  An ObservableExpression is a compiled expression which may be a reference to an observable value or structure or may be an operation upon other ObservableExpressions, e.g. a binary operator or method invocation.

ObservableExpressions may be created programmatically or parsed.  There is no dependency upon any particular language, but a parser (JavaExpressoParser) and operations are provided for expressions in an extended Java 8 language.  The parser can accept text containing a Java 8-ish expression and produce an ObservableExpression which is capable of assembling source values referenced in the expression into an observable that changes with the source values.

There are 3 layers to the Expresso API.  The first is compilation, which produces an ObservableExpression.

The second layer is interpretation.  The ObservableExpression.evaluate() method accepts a type and an evaluation environment.  (The third parameter is the offset from the start of the expression for reporting purposes and is generally zero when called from external code.)

The type is of type ModelInstanceType.  A ModelInstanceType contains a ModelType and any necessary parameter types for the model.  The Value and Action model types are generally the only ones used with the core Expresso API.  Other model types are available mostly for other APIs.

The result is an EvaluatedExpression for the given type.  This structure is capable of generating a value or action given a set of source values.  See [its documentation](#EvaluatedExpression) for more information.

The third layer is instantiation.  The EvaluatedExpression.get(ModelSetInstance) method obtains an actual observable structure that performs its duties with reference to the source values provided.

If an Action type is provided to the evaluate() method, the expression will be evaluated as something that can be called and produces a side effect.  An example of this is an increment, binary assignment operator, or method invocation.  Some expressions cannot be evaluated as an action and will throw an exception.  The Action type has a single parameter that is almost never used.  It can be set to void.  The result is an EvaluatedExpression capable of generating an ObservableAction.  The ObservableAction.act(Object) takes a parameter that is the notional cause of the action's invocation and can generally be null.  The action's isEnabled() method produces an ObservableValue whose message declares why the action is currently unavailable, or will be null if it is.

If a Value type is given the parameter (a TypeToken) should be the value of the result you want.  The expression will be evaluated as a SettableValue that pulls from and changes with any sources.  The set() method will cause a change to one or more of the source variables such that the expression evaluates to the given value.  The isEnabled() method reports why the value cannot currently be modified (or null if it can), and the isAcceptable() method is a test for potential values to be set.

## ExpressoEnv
The environment passed to the ObservableExpression.evaluate() method is of type ExpressoEnv.  This structure contains all the information needed by the expression to understand what it is evaluating and make any necessary connections.  It contains:
- Models.  The most important component of the environment is its model set.  This contains a set of declared models and values of various types.  This allows expressions to retrieve values by name, determine which method is intended by an invocation expression and obtain the reflective reference for execution, etc., etc.  See [ObservableModelSet](#Observable-Model-Set) for more information.
- A ClassView.  This fulfills the role of an imports section in a Java file, allowing classes, fields, and methods to be retrieved by name without full qualification.
- Sets of unary and binary operators.  These are capable of producing result values from input values as well as reversing the process and of reporting when the reversal is possible.
- A set of non-structured parsers.  The default Expresso java-based parser declares a special "external-literal" expression type which is declared similarly to a String, but with grave accent (\`) terminators instead of quotes.  An external literal is a value that can be parsed in a special way by type.  For example, one could provide a NonStructuredParser implementation that was able to parse dates by some format, and then one could parse the expression "\`7/7/2023\`" as a date object.  As a further example, one could provide date and duration non-structured parsers as well as a binary addition operator, whereupon the expression "\`7/7/2023\` + \`3w\`" could be parsed and evaluated to a date object reflecting 7/28/2023.  This feature makes specification of complex types much easier and cleaner and makes the Expresso API much more powerful and useful.
- Error reporting.  This is a structure containing information that ties a particular point in an expression back to a particular point in a source file.  This enables the Expresso API to point out errors exactly where they occurred in the source.

## EvaluatedExpression
The EvaluatedExpression that is evaluated from an ObservableExpression is an extension of InterpretedValueSynth, the structure for a value of the second layer of the [Observable Model Set](#Observable-Model-Set) API.  In addition to the get(ModelSetInstance) method and the other methods inherited from that structure, the expression-sourced sub-type provides extra information relevant to describing the expression, but not typically needed to make full use of the API.

# Observable Model Set
An ObservableModelSet is conceptually a set of values and sub-models for use in evaluating expressions and other Expresso-sourced data.

Like the expression side of Expresso, the ObservableModelSet API contains 3 layers: [Compilation](#Compilation), [Interpretation](#Interpretation), and [Instantiation](#Instantiation).

## Compilation
The first layer, Compilation, involves creating an ObservableModelSet.Built.  Fundamentally, this implies parsing for syntax but with no regard to value type or semantics.  Hence the ObservableExpression, the core class for this layer, requires no input regarding types or context in order to be parsed.

To create a model set, ObservableModelSet.build() is called, which creates a builder.  Into a builder, one may install various types of components:
- Sub-models. ObservableModelSet is hierarchical, and each model may have sub-models, which may itself have sub-models, and so on.  Values on sub-models may refer to values in super-models without qualification.
- Internal values.  The with() and withMaker() methods populate the model with a named CompiledModelValue.  This is an object that knows how to create a model value of some type.  It knows its model type, but any value types may not yet be known.
- External values.  These are references to values that may or must be specified as inputs to the model set.
- Runtime value.  These are placeholders that are to be installed in the model set upon instantiation.

## Interpretation
The second layer, Interpretation, involves evaluating compiled objects for type and forging all the connections that will be required for creating the final results.  This includes determining types, resolving reflected fields and methods and named variables.  The result of interpretation is a structure that has done all the work possible toward creating a useable result without having access to any source values.

Calling ObservableModelSet.Built.interpret() creates an InterpretedModelSet.  Each of the CompiledModelSynth values in the built model set is interpreted to create an InterpretedValueSynth.

## Instantiation
The third and last layer, Instantiation, involves input of source model values and creation of result values, which are observable structures linked to the source data and to each other.

InterpretedModelSet.createInstance(ExternalModelSet, Observable<?>) accepts a set of externally-supplied model values that may have been referenced by external value references populated into the model set builder and an observable which, when it fires, will cause all actively-maintained structures created by the model to be disposed of.  The return value is a ModelSetInstanceBuilder.  Into this may be put the runtime values whose references were created in the builder.  The build() method on this produces a ModelInstanceSet.

ModelInstanceSet's methods are not typically called externally, but rather on InterpretedValueSynth objects obtained from the InterpretedModelSet one may call get(ModelSetInstance) to retrieve the instance of the value represented by that value.

TODO

## Qonfig
Expressions are very nice, intuitive ways of deriving values from other source values, but they really only make sense for actions and values.  Expression syntax for manipulating other value types like collections would be very cumbersome and/or unintuitive.

For this reason, a [[Qonfig|https://github.com/Updownquark/Qommons/wiki/Qonfig]]-based API was developed to enable the declaration and manipulation of many different types of values.

TODO
