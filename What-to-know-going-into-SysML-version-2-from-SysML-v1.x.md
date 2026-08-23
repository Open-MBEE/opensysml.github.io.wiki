# 5 key things to know when starting in sysml2 from sysml 1

## 1 - SysML 2 has a complete text-based language to compliment the diagramatic language

* sysml1 funcitoned much more like a tool with a standard graphcial interface. SysML v2 makes the complete transition to being a real language. 
* what youll need to know as a modeler is that there is now a "code" or text based representation of the model. SysML is now a complete language written from the ground up for Systems Engineers.

## 2 - SysML no longer relies on primative diagram concepts with strict limits on what you can put in the diagrams. 
* instead sysml v2 completes the shift to views of the model. diagrams and other visualizations are defined by what is exposed and how it is shown instead of UML specific rules.
* this allows the model developer to focus entirely on building a representaion of the system that communicates to stakeholders and other consumers of model content. 

## 3 - SysML no longer suffers from a profoundly asyemetirc metamodel of terms for typing. 
* instead of having bizarre typing patterns such as parts being typed by blocks and value properties being typed by value types, a clean terminology is introduced where all definition based types all use "def" in the name. so parts are typed by part def. the pattern is consistent across the language.
* the benefit is that the overall language is MUCH simpler to use and understand. 

## 4 - SysML no longer strictly requires a type-first approach to modeling.
* SysML 2 focused heavily on the needs and practices of the Systems Engineering community. this resulted in a relaxation of the strict typing required in SysML 1. parts actions and other modeling elements can now be authored without forcing an upfront consideration of underlying definitions.
* the benefit is that the Systems Engineer can now more freely model top down problems where typing isnt known upfront or perhaps is not relevant or useful. this mirrors languages like matlab and python that are extremely popular with Engineers. SysML retains typing however such that Engineers now have the best of both worlds.

## 5 - Stereotypes and profiles are replaced by libraries and other language extensions
* sysml 2 has no support for stereotypes as such. instead it has much richer features focused around wholistic first class language features as part of the more comprehensive expansion of the language.
* this allows modelers to grow and expand the underlying reusability of models in terms of patterns, vocabularies, templates, frameworks and reusability. 






