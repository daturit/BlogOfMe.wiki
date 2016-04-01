## Swift Error Handling

**Swift Error Handling**

Error Handling is the process of responding and recovering from an error condition.

When a function or method fails, it is useful to understand what caused the failure and accordingly act towards providing a alternate solution or providing an informative alert to the end user.

Some of the error scenarios can be as follows:

* Try to access an object at an non existing index in an array or set
* Divide by 0 Scenario
* File not found
* Incorrect format of a file
* Incorrect level of access for a file
* Connection drop

## Sample Code

       do {

        try **expression**

        **statements**

    } catch pattern 1 {

        **statements**

    } catch pattern 2 where condition {

        **statements**

    }
