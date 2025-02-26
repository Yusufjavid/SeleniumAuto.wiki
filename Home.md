Welcome to the SeleniumAuto wiki!

# Core Java 
# Selenium Webdriver
# TestNG 👍 
![image](https://github.com/user-attachments/assets/f5efe276-183e-4a67-8202-64e4c7738bd4)

## xml:

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
    <suite name="All Test Suite"><test verbose="2" preserve-order="true"
                                   name="C:/Users/yusuf/IdeaProjects/SeleniumLoc1/src/test/java/org/SeleniumAuto1/TestFirstNG.java">
    <classes>
        <class name="org.SeleniumAuto1.TestFirstNG">
    <!--   <methods><include name="OpenApp"/>
    </methods>-->
        </class>
    </classes>
    </test>
    </suite>


1) Hard assertions
2) Soft assertions

Hard assertions
----
we can access from "Assert" class
methods are static
* if hard assertion failed then rest of the statements will not be executed.

software assertion
------
we can access though "SoftAssert"  object

SoftAssert sa=new SoftAssert();
sa.assertTrue()

EOM -- sa.assertAll();  //Mandatory for assert instantiate.

if soft assertion got failed then rest of the statemetns still execute.

Hard Assertions : 
> 1. assertEquals – 
> This is used to compare expected and actual values in the selenium webdriver. The assertion passes with no exception whenever the expected and actual values are same. But, if the actual and expected values are not same then assert fails with an exception and the test is marked as failed. 

> Syntax : 

> Assert.assertEquals(actual, expected); 
> 2. assertNotEquals – 
> This is just the opposite of assertEquals. The assertion passes with no exception whenever the expected and actual values are not same. But, if the actual and expected values are same then assert fails with an exception and the test is marked as failed. 

> Syntax : 

> Assert.assertNotEquals(actual, expected, message); 
> 3. assertTrue – 
> This type of assertion is used when you are checking if condition is true. That is when we are dealing with boolean values this assertion is used. Whenever test case passes it returns true and if condition is false then it skips the current method and jumps to next. 

> Syntax : 

> Assert.assertTrue(condition); 
> 4. assertFalse – 
> It checks if value returned is false or not. Whenever test case passes it aborts the method and gives an exception. 

> Syntax : 

> Assert.assertFalse(condition); 
> 5. assertNull – 
> This assertion checks if the object is null or not. It aborts the test if object is null and gives an exception. 

> Syntax : 

> Assert.assertNull(object);
> 6. assertNotNull – 
> This assertion checks if object is null or not. It aborts the test if object is not null that is if object is having any value and gives an exception. 

> Syntax : 

> Assert.assertNotNull(object);
***



 
# Cucumber BDD
# Framework (DDF,KDF,HDF)

[https://www.browserstack.com/guide/selenium-framework](https://www.browserstack.com/guide/selenium-framework)



