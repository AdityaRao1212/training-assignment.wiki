# What is Jolt?
Jolt stands for JsOn Language for Transform.

Jolt is a Java library that provides a way to transform JSON data from one structure to another structure. Here are some key points to explain the Jolt library:

* It is an open-source library developed by the GitHub community.
* The primary goal of Jolt is to transform JSON data from one structure to another using a set of transformation rules defined in a JSON document.
* Jolt supports various transformations, such as shifting, renaming, deleting, modifying, and adding fields to JSON data.
* Jolt operates on the JSON object level, meaning it can handle nested and complex JSON structures.
* Jolt supports multiple output formats, such as JSON, CSV, and TSV.
* Jolt is highly configurable and allows users to define custom transformations using JSON.
* Jolt is easy to integrate with existing Java projects, and it has no external dependencies.
* Jolt is widely used in various industries, including finance, healthcare, and e-commerce, to transform and process large amounts of JSON data.

# Jolt Transformations:
Jolt allows the below transformations to generate the desired result:

```
shift       : copies data from input to the output tree
default     : applies default values to the tree.
remove      : removes data from the tree.
sort        : sort the Map key values alphabetically. 
cardinality : adjusts the cardinality of input data.
```

## Using Shift Operation
Read values or portions of the input JSON tree and add them to specified locations in the output.
* Example: I have a bunch of things in the breadbox that I want to move to the countertop. Let’s move everything in the breadbox to the countertop.
Input JSON:
```
{
  "restaurant": {
    "rating": {
      "value": 3
    },
    "address": {
      "value": "India"
    }
  }
}
```

Jolt Spec:
```
[
  {
    "operation": "shift",
    "spec": {
      "restaurant": {
        "rating": {
          "value": "Restaurant Rating"
        }
      }
    }
  }
]
```

Output:
```
{
  "Restaurant Rating" : 3
}
```

![image](https://user-images.githubusercontent.com/72941052/230838944-574fe2fe-e602-4afb-acc4-81c7239fbf05.png)

## Using Default Operation:
Non-destructively adds values or arrays of values to the output JSON.
* Example: I want to slice up loaf1 of bread if it exists. Let’s add an array of slices to loaf1.

Input JSON:
```
{
  "counterTop": {
    "loaf1": {
      "type": "white"
    },
    "loaf2": {
      "type": "wheat"
    },
    "jar1": {
      "contents": "peanut butter"
    },
    "jar2": {
      "contents": "jelly"
    }
  }
}
```

Jolt Spec:
```
 [
   {
     "operation": "default",
     "spec": {
       "counterTop": {
         "loaf1": {
           "slices": [
               "slice1",
               "slice2",
               "slice3",
               "slice4"
             ]
         }
       }
     }
     }
   ]

```

Output:
```
{
  "counterTop" : {
    "loaf1" : {
      "type" : "white",
      "slices" : [ "slice1", "slice2", "slice3", "slice4" ]
    },
    "loaf2" : {
      "type" : "wheat"
    },
    "jar1" : {
      "contents" : "peanut butter"
    },
    "jar2" : {
      "contents" : "jelly"
    }
  }
}

```

![image](https://user-images.githubusercontent.com/72941052/230849561-9eee3043-6896-4471-8a45-3f8f70cd94fe.png)

## Using Cardinality Operation:
Cardinality: Transforms elements in the input JSON to single values or to arrays (lists) in the output.
* Example: I have too many slices of bread. No matter how many there are, I just want the first one in the array, but as a single value.

Input:
```
{
  "counterTop": {
    "loaf1": {
      "type": "white",
      "slices": [
        "slice1",
        "slice2",
        "slice3",
        "slice4"
      ]
    },
    "loaf2": {
      "type": "wheat"
    },
    "jar1": {
      "contents": "peanut butter"
    },
    "jar2": {
      "contents": "jelly"
    }
  }
}
```

Spec:
```
[
  {
    "operation": "cardinality",
    "spec": {
      "counterTop": {
        "loaf1": {
          "slices": "ONE"
        }
      }
    }
    }
  ]
```

Output:
```
{
  "counterTop" : {
    "loaf1" : {
      "type" : "white",
      "slices" : "slice1"
    },
    "loaf2" : {
      "type" : "wheat"
    },
    "jar1" : {
      "contents" : "peanut butter"
    },
    "jar2" : {
      "contents" : "jelly"
    }
  }
}
```
![image](https://user-images.githubusercontent.com/72941052/230849877-3341f7e9-b204-41b1-9a09-b54e294ef494.png)

## Using Remove Operation:
Remove elements if found in the input JSON.
* Example: I don’t really want loaf2 or jar1 (who needs whole wheat bread or peanut butter when you have jelly on pain bread!). Let’s remove loaf2 and jar2.

Input:
```
{
  "counterTop": {
    "loaf1": {
      "type": "white",
      "slices": "slice1"
    },
    "loaf2": {
      "type": "wheat"
    },
    "jar1": {
      "contents": "peanut butter"
    },
    "jar2": {
      "contents": "jelly"
    }
  }
}
```
Spec:
```
[
  {
    "operation": "remove",
    "spec": {
      "counterTop": {
        "loaf2": "",
        "jar1": ""
      }
    }
    }
  ]
```

Output:
```
{
  "counterTop" : {
    "loaf1" : {
      "type" : "white",
      "slices" : "slice1"
    },
    "jar2" : {
      "contents" : "jelly"
    }
  }
}
```

![image](https://user-images.githubusercontent.com/72941052/230851133-bac1fbe6-bf25-4f07-af37-8ad9db665a26.png)

## Using Modify Operation:
Write calculated values to elements in the target JSON. Calculations include basic string and math operations (toLower, toUpper, concat, min/max/abs, toInteger, toDouble, toLong and can be applied to source JSON values.
* Example: I really like jelly. Let’s make whatever’s in jar1 ALL CAPS!

Input:
```
{
  "counterTop": {
    "loaf1": {
      "type": "white",
      "slices": "slice1"
    },
    "jar2": {
      "contents": "jelly"
    }
  }
}
```

Spec:
```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "counterTop": {
        "jar2": {
          "contents": "=toUpper"
        }
      }
    }
  }
]
```

Output:
```
{
  "counterTop" : {
    "loaf1" : {
      "type" : "white",
      "slices" : "slice1"
    },
    "jar2" : {
      "contents" : "JELLY"
    }
  }
}
```

![image](https://user-images.githubusercontent.com/72941052/230865850-b9e99bd2-5998-40d5-ab98-e6eff316ea67.png)

## Using Sort Operation:
Sorts all arrays and maps from the input JSON into the output. Sort cannot be configured beyond this all-or-nothing sort. Let’s put the jelly first to make it easier to spread on the bread later:
* Example: Let's sort the ingredients so that the jelly comes first. Jelly is more important, and it will be easier to spread that way.

Input:
```
{
  "counterTop": {
    "loaf1": {
      "type": "white",
      "slices": "slice1"
    },
    "jar2": {
      "contents": "JELLY"
    }
  }
}
```

Spec:
```
[
  {
    "operation": "sort"
    }
  ]
```

Output:
```
{
  "counterTop" : {
    "jar2" : {
      "contents" : "JELLY"
    },
    "loaf1" : {
      "slices" : "slice1",
      "type" : "white"
    }
  }
}
```
![image](https://user-images.githubusercontent.com/72941052/230867259-638cbee6-4843-45fc-9c70-d20d437eaf06.png)

# Wildcards and operators:

## Input Side or Left Hand Side:

### * (Asterisk):
The asterisk wildcard traverses and reads each element in the source JSON at the level of the preceding search specification. Typically, the asterisk wildcard will return an array of features/elements.
* Example: Rather than just one source element, such as the breadbox, let’s grab everything, no matter what element it’s in, and put it on the counter.


![image](https://user-images.githubusercontent.com/72941052/230890127-0c37fe8a-49f0-48b6-9c08-aca28b258d8c.png)

### @ (“at” or arobase): Can be used on both LHS and RHS.
The “at” wildcard traverses backward up the source JSON and returns the entire tree or value at the specified position.
@ or @0 (return value or tree of the matched key from the input JSON)
* Example: Let’s say I take a look at the jelly in jar2, and it has spoiled – We can use @contents to just toss the jelly into the garbage, but if the jelly is terribly wrong, we can use @ or @0 to throw out everything in the jar, @1 to throw out everything in the fridge, or @2 to toss the whole kitchen into the garbage!

![image](https://user-images.githubusercontent.com/72941052/230890602-2ef56ec4-9039-4fe9-9946-c7ee5fa7a588.png)

### | (pipe):
It allows referencing multiple fields or objects of an input JSON so that, regardless of the name of the field or object, its value is allocated to the same destination in the output JSON.
Input:
```
{
  "customer": {
    "fullName": "Customer Example",
    "email": "customer-example@email.com"
  }
}
```

Spec:
```
[
  {
    "operation": "shift",
    "spec": {
      "customer": {
        "fullName|customerName": "customer.name",
        "email": "customer.&"
      }
    }
  }
]
```
Output:
```
{
  "customer" : {
    "name" : "Customer Example",
    "email" : "customer-example@email.com"
  }
}
```

## Output Side or Right-Hand Side:
### & (Ampersand)
The ampersand wildcard traverses backward up the source JSON tree, beginning at the level of the preceding match. It returns only the value or key name (not the tree). The ampersand can be used in three ways:
1.  & or &0 (return the name of the matched key from the input JSON)

* Example: Let’s look at jar2 more closely, but I only care about what’s in it. We’ll just put the value of “contents” into the same element’s name (@0)


![image](https://user-images.githubusercontent.com/72941052/231065276-cb729222-f998-47e6-a7f2-14b0c11d502f.png)

2. &n (walk back up the tree ‘n’ levels and return the key name from the specified level)
* Example: Since the extra “contents” key is a bit superfluous, let’s just use the name of the parent element (&1) instead.
![image](https://user-images.githubusercontent.com/72941052/231065521-40a55d04-9558-4d9a-91b4-23ca68aa5a1c.png)

3. &(n,x) (walk back up the tree ‘n’ levels and return the key name from the xth child of the key at that level)
* Example: We really just want to know where to look for jelly, no matter what container it’s in. Let’s look at the top-level parent’s name instead (&(2,0))

![image](https://user-images.githubusercontent.com/72941052/231065647-2611e766-f233-4c85-994a-28a20ef06201.png)


## $ (Dollar)
References the name of a field or object contained in the input JSON to be used as the value of a field or object in the output JSON.

![image](https://user-images.githubusercontent.com/72941052/231143491-b776a30b-fd4f-43f8-8e7b-0c33a91f1bd5.png)


## # (Can be used for both LHS and RHS).
If used in LHS, it has the function of entering values ​​manually in the output JSON.
In RHS, on the other hand, it is applicable only to create lists and has the function of grouping certain content of the input JSON within the list to be created.
* LHS Example:

![image](https://user-images.githubusercontent.com/72941052/231146238-164397b6-e102-4290-85b8-0dd8297c8839.png)

* RHS Example:

![image](https://user-images.githubusercontent.com/72941052/231147569-5f8ec3ae-5659-4d08-bcf7-071be08ed513.png)


# Functions:

## Math Functions

* intSubtract(a,b) returns the value of a - b.
* doubleSum(list) - return sum of double array.
* divide(dividend, divisor) - returns double value.
* divideAndRound(no. of decimal places, dividend, divisor)
* min(a,b) - take two arguments and return minimum of them.
* max(a,b) - take two arguments and return maximum of them.
* avg(list) - return average in double.
* abs(value) - return absolute value.
* intSum(list) - return sum of int array.

Input
```
{
  "product": {
    "value": 100,
    "measure": 10
  }
}
```

Spec
```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "product": {
        "min": "=min(@(1,value),@(1,measure))",
        "max": "=max(@(1,value),@(1,measure))",
        "abs": "=abs(@(1,value))",
        "avg": "=avg(@(1,value),@(1,measure))",
        "intSum": "=intSum(@(1,value),@(1,measure))",
        "doubleSum": "=doubleSum(@(1,value),@(1,measure))",
        "longSum": "=longSum(@(1,value),@(1,measure))",
        "intSubtract": "=intSubtract(@(1,value),@(1,measure))",
        "doubleSubtract": "=doubleSubtract(@(1,value),@(1,measure))",
        "longSubtract": "=longSubtract(@(1,value),@(1,measure))",
        "divide": "=divide(@(1,value),@(1,measure))",
        "divideAndRound": "=divideAndRound(@(1,value),@(1,measure))",
        "multiply": "=divide(1,@(1,value),@(1,measure))"
      }
    }
  }
]
```

Output:
```
{
  "product": {
    "value": 100,
    "measure": 10,
    "min": 10,
    "max": 100,
    "abs": 100,
    "avg": 55,
    "intSum": 110,
    "doubleSum": 110,
    "longSum": 110,
    "intSubtract": 90,
    "doubleSubtract": 90,
    "longSubtract": 90,
    "divide": 10,
    "divideAndRound": 10
  }
}
```

## List Functions

* sort(list) - sorts the list and returns
* size(list) - returns the size of list
* firstElement(list) - returns first element
* lastElement(list) - returns last element
* elementAt(list,index) - returns element at # index

Input:
```
{
  "product": {
    "array": ["c", "t", "m", "a"],
    "stringField": "123"
  }
}
```

Spec:
```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "product": {
        "firstElement": "=firstElement(@(1,array))",
        "lastElement": "=lastElement(@(1,array))",
        "elementAt": "=elementAt(@(1,array),2)",
        "toList": "=toList(@(1,stringField))",
        "sort": "=sort(@(1,array))"
      }
    }
  }
]
```

Output
```
{
  "product": {
    "array": ["c", "t", "m", "a"],
    "stringField": "123",
    "firstElement": "c",
    "lastElement": "a",
    "toList": ["123"],
    "sort": ["a", "c", "m", "t"]
  }
}
```

## Type Conversion functions
* toBoolean - convert strings to a boolean, case-insensitive
* size - returns the size
* squashNull - It will look at 1 levels below the object or list
* recursivelySquashNulls - It will look at all levels below the object or list
* toString - convert the number to a String
* toInteger - If they don't exist, then fill in default values
* toLong - If they don't exist, then fill in default values.
* toDouble - If they don't exist, then fill in default values.
Input
```
{
  "product": {
    "value": 10.5,
    "stringBoolean": "true",
    "objectWithNull": {
      "fielWithValue": "ABC",
      "nullField": null
    }
  }
}
```

Spec
```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "product": {
        "toInteger": "=toInteger(@(1,value))",
        "toDouble": "=toDouble(@(1,value))",
        "toLong": "=toLong(@(1,value))",
        "toBoolean": "=toBoolean(@(1,stringBoolean))",
        "toString": "=toString(@(1,value))",
        "recursivelySquashNulls": "=recursivelySquashNulls(@(1,objectWithNull))",
        "squashNulls": "=squashNulls(@(1,objectWithNull))",
        "size": "=size(@(1,objectWithNull))"
      }
    }
  }
]
```

Output:
```
{
  "product": {
    "value": 10.5,
    "stringBoolean": "true",
    "objectWithNull": {
      "fielWithValue": "ABC"
    },
    "toInteger": 10,
    "toDouble": 10.5,
    "toLong": 10,
    "toBoolean": true,
    "toString": "10.5",
    "recursivelySquashNulls": {
      "fielWithValue": "ABC"
    },
    "squashNulls": {
      "fielWithValue": "ABC"
    },
    "size": 1
  }
}
```

## String Functions

* leftPad(string, length, fillBy) - string length is less than length then fills it from left.
* rightPad(string, length, fillBy) - string length is less than length then fills it from right.
* trim(string) - removes extra spaces from beginning and end of string.
* substring(string, start_Index, end_Index-1) - return substring from given indexes.
* concat(firstString, “concat by”, lastString) - concatenate two strings.
* toUpper(String) - convert string into uppercase.
* toLower(String) - convert string into lowercase.
* join(“join by”, list) - joins the list by passed argument.
* split(“split by” string) - split the string by passed argument.

Input
```
{
  "product": {
    "product": "Product A",
    "company": "company a",
    "value": "100",
    "measureWithSpaces": "10 meters"
  }
}
```

Spec
```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "product": {
        "product": "=toLower(@(1,product))",
        "company": "=toUpper(@(1,company))",
        "product_company": "=concat(@(1,product),'_',@(1,company))",
        "joinProductCompany": "=join(' - ',@(1,product),@(1,company))",
        "splitProductCompany": "=split('[-]',@(1,joinProductCompany))",
        "substringProduct": "=substring(@(1,product),0,4)",
        "value": "=leftPad(@(1,value),6,'A')",
        "measure": "=trim(@(1,measureWithSpaces))",
        "length": "=size(@(1,measure))"
      }
    }
  }
]
```

Output
```
{
  "product": {
    "product": "product a",
    "company": "COMPANY A",
    "value": "AAA100",
    "measureWithSpaces": "10 meters",
    "product_company": "product a_COMPANY A",
    "joinProductCompany": "product a - COMPANY A",
    "splitProductCompany": ["product a ", " COMPANY A"],
    "substringProduct": "prod",
    "measure": "10 meters",
    "length": 9
  }
}
```

# Advantages:
* **Easy to use**: Jolt library is easy to use, and developers can define the JSON transformation rules in a simple and intuitive way using the JSON language.

* **Flexible**: Jolt library provides a wide range of transformation operations, including shifting, renaming, deleting, modifying, and adding fields to JSON data. This flexibility allows developers to handle complex JSON structures efficiently.

* **Fast**: Jolt library is designed to be fast and efficient, making it suitable for handling large volumes of JSON data. It achieves high performance by using a streaming approach to transform JSON data.

* **Configurable**: Jolt library is highly configurable, and developers can define custom transformations using JSON. This flexibility allows developers to create transformation rules specific to their use case.

* **Scalable**: Jolt library is scalable and can handle large volumes of JSON data with ease. It supports multiple output formats, including JSON, CSV, and TSV, which makes it suitable for use in various industries.

* **Open-source**: Jolt library is open-source, which means that developers can access the source code and contribute to its development. This openness fosters innovation and ensures that the library remains up-to-date.

* **Java-based**: The Jolt library is Java-based, which makes it easy to integrate with existing Java projects. It has no external dependencies, which makes it easy to deploy and manage.

# Disadvantages:
* **Limited documentation**: Although Jolt has some documentation available, it can be limited in scope, which can make it difficult for new developers to get started with the library.

* **Steep learning curve**: Jolt uses a specific JSON transformation syntax, which can take some time for developers to learn and master. This steep learning curve may make it difficult for some developers to use the library effectively.

* **Requires manual configuration**: Jolt requires developers to define transformation rules manually, which can be time-consuming and error-prone. Developers need to have a good understanding of the JSON data structure to use the library effectively.

* **No graphical user interface**: Jolt does not provide a graphical user interface, which may make it difficult for some users to visualize the transformation process.

* **Limited community support**: Although Jolt is an open-source library, community support may be limited compared to other open-source libraries. This can result in slower development and bug fixing.

* **Not suitable for all use cases**: Jolt is designed specifically for JSON data transformation and may not be suitable for all use cases. For example, it may not be suitable for handling large volumes of data or real-time data processing.


# Alternatives for Jolt:
* **Jackson**: Jackson is a popular JSON library for Java that includes a data binding API and a streaming API for handling JSON data. It supports various JSON transformations, such as filtering, adding, deleting, and modifying fields in JSON data.

* **Gson**: Gson is a lightweight JSON library for Java that provides a simple API for converting Java objects to and from JSON format. It supports various types of JSON transformations, such as renaming, excluding, and custom serialization.

* **JsonPath**: JsonPath is a library that provides a simple API for extracting data from JSON documents using XPath-like expressions. It allows developers to query JSON data and extract specific fields from it.

* **JQ**: JQ is a command-line tool and JSON processor that provides a simple and expressive language for filtering and transforming JSON data. It supports various transformations, such as filtering, mapping, and grouping.

* **JSONata**: JSONata is a query and transformation language for JSON data that provides a simple and intuitive syntax for working with JSON data. It supports various types of transformations, such as filtering, mapping, and aggregating.