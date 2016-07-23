The relational model representing a Java code base is described as follows:

# Tables

### COMPILATION_UNIT

A compilation unit represents a java file containing one or multiple Java type definition:

| column  	| type    	| description             	|
|---------	|---------	|-------------------------	|
| ID      	| INT     	| The compilation unit id 	|
| NAME    	| VARCHAR 	| The file name           	|
| PACKAGE 	| VARCHAR 	| The package declaration 	|

### TYPE

This table represents a Java type which can be a Class, an interface, an annotation or an enumeration:

| column  	 | type    	| description             	|
|---------	 |---------	|-------------------------	|
| ID      	 | INT     	| The type id 	|
| NAME    	 | VARCHAR 	| The type name           	|
| IS_PUBLIC 	 | INT 	        | 1 if the type is public, 0 otherwise |
| IS_STATIC 	 | INT 	        | 1 if the type is static, 0 otherwise 	|
| IS_FINAL 	 | INT 	        | 1 if the type is final, 0 otherwise 	|
| IS_ABSTRACT 	 | INT 	        | 1 if the type is abstract, 0 otherwise 	|
| IS_CLASS 	 | INT 	        | 1 if the type is a class, 0 otherwise 	|
| IS_INTERFACE 	 | INT 	        | 1 if the type is an interface, 0 otherwise 	|
| IS_ENUMERATION | INT 	        | 1 if the type is an enumeration, 0 otherwise 	|
| IS_ANNOTATION  | INT 	        | 1 if the type is an annotation, 0 otherwise 	|
| CU_ID 	 | INT 	        | The id of the compilation unit in which this type is defined	|

### FIELD

This table represents a Java field:

| column  	 | type    	| description             	|
|---------	 |---------	|-------------------------	|
| ID      	 | INT     	| The field id 	|
| NAME    	 | VARCHAR 	| The field name           	|
| TYPE    	 | VARCHAR 	| The field type           	|
| IS_PUBLIC 	 | INT 	        | 1 if the field is public, 0 otherwise |
| IS_STATIC 	 | INT 	        | 1 if the field is static, 0 otherwise 	|
| IS_FINAL 	 | INT 	        | 1 if the field is final, 0 otherwise 	|
| IS_TRANSIENT 	 | INT 	        | 1 if the field is transient, 0 otherwise 	|
| TYPE_ID 	 | INT 	        | The id of the type in which this field is declared	|

### METHOD

This table represents a Java method:

| column  	 | type    	| description             	|
|---------	 |---------	|-------------------------	|
| ID      	 | INT     	| The method id 	|
| NAME    	 | VARCHAR 	| The method name           	|
| IS_PUBLIC 	 | INT 	        | 1 if the method is public, 0 otherwise |
| IS_STATIC 	 | INT 	        | 1 if the method is static, 0 otherwise 	|
| IS_FINAL 	 | INT 	        | 1 if the method is final, 0 otherwise 	|
| IS_ABSTRACT 	 | INT 	        | 1 if the method is abstract, 0 otherwise 	|
| IS_CONSTRUCTOR 	 | INT 	        | 1 if the method is a constructor, 0 otherwise 	|
| TYPE_ID 	 | INT 	        | The id of the type in which this method is declared	|

### PARAMETER

This table represents a Java method's parameter:

| column  	 | type    	| description             	|
|---------	 |---------	|-------------------------	|
| ID      	 | INT     	| The parameter id 	|
| NAME    	 | VARCHAR 	| The parameter name           	|
| TYPE    	 | VARCHAR 	| The parameter type           	|
| METHOD_ID 	 | INT 	        | The id of the method in which this parameter is declared	|

# Views

### CLASS

This table represents a Java class:

| column  	 | type    	| description             	|
|---------	 |---------	|-------------------------	|
| ID      	 | INT     	| The class id 	|
| NAME    	 | VARCHAR 	| The class name           	|
| IS_PUBLIC 	 | INT 	        | 1 if the class is public, 0 otherwise |
| IS_STATIC 	 | INT 	        | 1 if the class is static, 0 otherwise 	|
| IS_FINAL 	 | INT 	        | 1 if the class is final, 0 otherwise 	|
| IS_ABSTRACT 	 | INT 	        | 1 if the class is abstract, 0 otherwise 	|
| CU_ID 	 | INT 	        | The id of the compilation unit in which this class is defined	|

### INTERFACE

This table represents a Java interface:

| column  	 | type    	| description             	|
|---------	 |---------	|-------------------------	|
| ID      	 | INT     	| The interface id 	|
| NAME    	 | VARCHAR 	| The interface name           	|
| IS_PUBLIC 	 | INT 	        | 1 if the interface is public, 0 otherwise |
| CU_ID 	 | INT 	        | The id of the compilation unit in which this interface is defined	|

### ENUMERATION

This table represents a Java enumeration:

| column  	 | type    	| description             	|
|---------	 |---------	|-------------------------	|
| ID      	 | INT     	| The enumeration id 	|
| NAME    	 | VARCHAR 	| The enumeration name           	|
| IS_PUBLIC 	 | INT 	        | 1 if the enumeration is public, 0 otherwise |
| CU_ID 	 | INT 	        | The id of the compilation unit in which this enumeration is defined	|

### ANNOTATION

This table represents a Java annotation:

| column  	 | type    	| description             	|
|---------	 |---------	|-------------------------	|
| ID      	 | INT     	| The annotation id 	|
| NAME    	 | VARCHAR 	| The annotation name           	|
| IS_PUBLIC 	 | INT 	        | 1 if the annotation is public, 0 otherwise |
| CU_ID 	 | INT 	        | The id of the compilation unit in which this annotation is defined	|

### CONSTRUCTOR

This table represents a Java constructor. A constructor is a special method, this is why this table is a view ont the METHOD table:

| column  	 | type    	| description             	|
|---------	 |---------	|-------------------------	|
| ID      	 | INT     	| The constructor id 	|
| NAME    	 | VARCHAR 	| The constructor name           	|
| IS_PUBLIC 	 | INT 	        | 1 if the constructor is public, 0 otherwise |
| TYPE_ID 	 | INT 	        | The id of the type in which this constructor is defined	|

# Relations

### EXTENDS

This is a relation between a type and it's base type. It is calculated from the "extends" key word in Java code. It can represent the relation between a class and it's base class or an interface and it's base interface:

| column  	 | type    	| description             	|
|---------	 |---------	|-------------------------	|
| TYPE_ID      	 | INT     	| The annotation id 	|
| EXTENDED_TYPE_ID      	 | INT     	| The annotation id 	|

### IMPLEMENTS

This is a relation between a class and the interface(s) it is implementing:

| column  	           | type    	| description             	|
|---------	           |---------	|-------------------------	|
| CLASS_ID      	   | INT     	| The class id 	|
| IMPLEMENTED_INTERFACE_ID | INT     	| The implemented interface id 	|

### ANNOTATED_WITH

This is a relation between an element and the annotation declared on that element. An element can be any of `java.lang.annotation.ElementType`:

| column  	 | type    	| description             	|
|---------	 |---------	|-------------------------	|
| TYPE_ID      	 | INT     	| The type id 	|
| ANNOTATION_ID  | INT     	| The annotation id 	|

Note: As of version 0.1, only annotation on classes/interfaces are indexed. Annotations on fields, methods and parameters will be added in future versions.