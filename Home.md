# Import
Importing a module can be done in two ways
> import module_name<br/>
> from module_name import module_element

Multiple import statements must be indicated in multiple lines

**Import Types**

1. Core Module (import os)
1. Submodule (from os import system)
1. Custom Module (import messageHelper)

Import statements must be grouped and ordered as the **Import Types**

Alpabetical order is encouraged between imports of the same type

**Correct**

> import os<br/>
> import os as operating_system<br/>
> from os import system<br/>
> from os import system as os_system<br/>
> import os<br/>
> import sys

**Incorrect**

> from os import *<br/>
> import os, sys

## Naming

Names must be explanatory enough, the length is not important

Abbreviation must be avoided

## Variable Naming | Data Member Naming | Parameter Naming

Names must indicate its value type (data type if possible) as much as possible

> arrays => a plural name of its content<br/>
> dictionary => the combination of its key and value types and 'map' keyword

Names must not contain capital letters

Words must be seperated with an underscore (_) in case of multi-word names

Constant variables (like preprocessor directives in C++, i.e., #define) can be named with full of capital letters, and seperated with underscore (_) for multi-word names

Avoid one letter names as much as possible

See also **Naming**

**Correct**

> number_of_errors = 5<br/><br/>
> company_name = "My Company"<br/><br/>
> secondary_factor = 2.05<br/><br/>
> ordinal_numbers = [<br/>
> <pre>&#x09;"First",</pre>
> <pre>&#x09;"Second",</pre>
> <pre>&#x09;"Third"</pre>
> ]<br/><br/>
> ordinal_numbers_map = {<br/>
> <pre>&#x09;"First": 1,</pre>
> <pre>&#x09;"Second": 2,</pre>
> <pre>&#x09;"First": 3</pre>
> }<br/><br/>
> city_town_pair = ("Ankara", "Ulus")<br/><br/>
> PI = 3.14<br/><br/>
> MAXIMUM_NUMBER_OF_USERS = 5<br/><br/>

**Incorrect**

> num_of_err = 5<br/><br/>
> numberOfErrors = 5<br/><br/>
> NumberOfErrors = 5<br/><br/>
> company_name = 1<br/><br/>
> sec_fac = 2.05<br/><br/>
> scfctr = 2.05<br/><br/>
> number_array = [<br/>
> <pre>&#x09;"First",</pre>
> <pre>&#x09;"Second",</pre>
> <pre>&#x09;"Third"</pre>
> ]<br/><br/>
> x = {<br/>
> <pre>&#x09;"First": 1,</pre>
> <pre>&#x09;"First": 2,</pre>
> <pre>&#x09;"First": 3</pre>
> }<br/><br/>
> pair = ("Ankara", "Ulus")<br/><br/>
> Pi = 3.14<br/><br/>
> Maximum_Number_Of_Users = 5<br/><br/>

## Function Naming | Method Member Naming

Names must indicate the function's parameters and return value as much as possible

Names must start with a small letter

Names must start with a verb

For those returning True/False, names can start with 'is' keyword

Words must be seperated with capitalization (each word must start with a capital letter except the first one) in case of multi-word names

Use of underscore (_) is forbidden

See also **[Naming]**

See also **[Parameter Naming]**

**Correct**

> def divide(divident, divisor)<br/><br/>
> def createMessageFromName(name)<br/><br/>
> def isUserInputCorrect(user_input)<br/><br/>
> def getFirstCharacter(input_string)

**Incorrect**

> def div(p1, p2)<br/><br/>
> def create_message_from_name(name)<br/><br/>
> def userInputCorrect(user_input)<br/><br/>
> def GetFirstCharacter(input_string)

## Class Naming

Names must indicate the class' tasks as much as possible

Names must start with a capital letter

Words must be seperated with capitalization (each word must start with a capital letter except the first one) in case of multi-word names

Use of underscore (_) is forbidden

See also **[Naming]**

**Correct**

> class User<br/><br/>
> class ApplicationTracker<br/><br/>
> class FirstStepAnalyzer

**Incorrect**

> class user<br/><br/>
> class application_tracker<br/><br/>
> class firstStepAnalyzer

## File Naming | Module Naming

Names must indicate the module's submodules, classes, functions as much as possible

Words must be seperated with capitalization (each word must start with a capital letter except the first one) in case of multi-word names

Use of underscore (_) is forbidden

See also **[Naming]**

**Correct**

> user.py<br/><br/>
> applicationTracker.py<br/><br/>
> firstStepAnalyzer.py

**Incorrect**

> application_tracker.py<br/><br/>
> FirstStepAnalyzer.py

## Blank Lines

Use of more than one blank lines consecutively is forbidden

Do not use blank lines between consecutive import statement of the same type

See also **[Import Types]**

**Correct**

> import os <br/>
> import sys

**Incorrect**

> import os <br/><br/>
> import sys


Use an blank line between import type groups
See also **[Import Types]**

**Correct**

> import os <br/>
> import sys <br/> <br/>
> from threading import Semaphore <br/>
> from time import localtime <br/> <br/>
> import userController <br/>
> import messageHelper

**Incorrect**

> import os <br/>
> import sys <br/>
> from threading import Semaphore <br/>
> from time import localtime <br/>
> import userController <br/>
> import messageHelper <br/>

**Incorrect**

> import os <br/>
> import sys <br/> <br/>
> import userController <br/>
> import messageHandler <br/> <br/>
> from threading import Semaphore <br/>
> from time import localtime <br/>

Use an blank line between class and/or function/method definitions and between class declaration and its first method declaration (i.e., __init__)

**Correct**

> def myFunction(): <br/>
> ... <br/> <br/>

> def mySecondFunction(): <br/>
> ... <br/> <br/>

> class myClass: <br/>
> ... <br/> <br/>

> def myThirdFunction(): <br/>
> ... <br/>

**Incorrect**

> def myFunction(): <br/>
> ... <br/>
> def mySecondFunction(): <br/>
> ... <br/> <br/> <br/> <br/>
> class myClass: <br/>
> ...<br/>
>def myThirdFunction(): <br/>
> ...

Single blank lines can be used between logical blocks in a function/method

## Spaces

Use of more than one spaces is forbidden
	
Use of spaces (even one space) is forbidden in the following cases

* before a colon (:)

* before a comma (,)

* before any kind of right parenthesis (), ], })

* after any kind of left parenthesis ((, [, {)

* before and after equal (=) in default value assigning of parameters and named parameter assignments

* between function/method name and parenthesis in function/method declaration and calling

* between array/dictionary name and bracket/curly brace

* at the end of lines

Use of a space is a must in the following cases

* after a colon (:) in dictionary key value assignment (array slicing is excluded)

* after comma (,) between parameters in function/method declation or calling

* before and after logical operators (=, <, <=, >, >=, !=, etc.) in variable/member assigning

## Parentesis in Statements

Use of parentesis is forbidden in following cases

* if statements

* while statements

* for statements

* switch/case statements

Use of parenthesis in complex logical statements is encouraged for readibility

## Indentation (Multi-line initialization)

Initialization of arrays and dictionaries must be done in the example below.

**Correct**

> messages = [ <br/>
> <pre>&#x09;"First Message",</pre>
> <pre>&#x09;"Second Message",</pre>
> <pre>&#x09;"Third Message"</pre>
> ]<br/><br/>

> messages_map = {<br/>
> <pre>&#x09;"First Message": 1,</pre>
> <pre>&#x09;"Second Message": 2,</pre>
> <pre>&#x09;"Third Message": 3</pre>
> }<br/>

**Incorrect**

> messages = ["First Message",<br/>
> <pre>&#x09;"Second Message",</pre>
> <pre>&#x09;"Third Message"</pre>
> ]<br/><br/>

> messages = ["First Message",<br/>
> <pre>&#x09;"Second Message",</pre>
> <pre>&#x09;"Third Message"]</pre><br/>

> messages = ["First Message", "Second Message", "Third Message"]<br/><br/>

> messages_map = {"First Message": 1,<br/>
> <pre>&#x09;"Second Message": 2,</pre>
> <pre>&#x09;"Third Message": 3</pre>
> }<br/><br/>

> messages_map = {"First Message": 1,<br/>
> <pre>&#x09;"Second Message": 2,</pre>
> <pre>&#x09;"Third Message": 3</pre><br/>

> messages_map = {"First Message": 1, "Second Message": 2, "Third Message": 3}

## String Quotes

Always use double quotes ("") for string declarations

In case of nested strings, use double quotes ("") in outer and single quotes in the inner string (i.e., "This is my 'name' string")

## Block Comments
	
Use single quotes (''') for comment blocks

Keep comment indicators (''') in one line both at the start and at the end

Use indentation for each line (logical comment blocks can be seperated with indentation)

**Correct**

> ''' <br/>
> This is comment line<br/>
> '''<br/><br/>

> '''<br/>
> This is comment line 1<br/>
> This is comment line 2<br/>
> This is comment line 3<br/>
> '''

**Incorrect**

> '''This is comment line 1<br/>
> This is comment line 2<br/>
> This is comment line 3<br/>
> '''<br/><br/>

> '''This is comment line 1<br/>
> This is comment line 1.a<br/>
> This is comment line 1.b<br/>
> This is comment line 2<br/>
> This is comment line 3'''<br/><br/>

> '''This is comment line'''<br/><br/>

> """<br/>
> This is comment line<br/>
> """

## Inline comments
	
Use number sign (#) for inline or one line comments with spaces before and after the sign

**Correct**

> error_code = 5 # This is an inline comment

**Incorrect**

> error_code = 5#This is an inline comment<br/>
> error_code = 5# This is an inline comment<br/>
> error_code = 5 #This is an inline comment