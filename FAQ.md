# Frequently asked questions

## How are return types of functions generated?

It depends on your SELECT statements in the stored procedure. Use the table below to see what your return type would be.

<table>
    <thead>
        <tr>
            <th>Number of SELECT statements</th>
            <th>Number of columns</th>
            <th>Number of rows</th>
            <th>Return type</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=4>One SELECT</td>
            <td rowspan=2>One column</td>
            <td>One row (uses TOP 1 clause)</td>
            <td>Returns a primitive that matches the column data type.</td>
        </tr>
        <tr>
            <td>Many rows</td>
            <td>Returns IEnumerable&lt;T&gt; where T is a primitive matching the column data type.</td>
        </tr>
        <tr>
            <td rowspan=2>Many columns</td>
            <td>One row (uses TOP 1 clause)</td>
            <td>Returns a single instance of a generated DTO object.</td>
        </tr>
        <tr>
            <td>Many rows</td>
            <td>Returns IEnumerable&lt;T&gt; where T is a generated DTO object.</td>
        </tr>
        <tr>
            <td>Many SELECT's</td>
            <td>Any</td>
            <td>Any</td>
            <td>Returns an object with properties named "Result", "Result2", "Result3", etc. All properties are IEnumerable&lt;T&gt; where T is a generated DTO.</td>
        </tr>
    </tbody>
</table>


## Why does my `SELECT someFunction()` return type `Object`?
* There are instances where a data type might not be able to be inferred by SqlSharpener and, therefore, defaults to type `Object`. I'm still working on this. The work-around for now is to wrap your code in a `CAST` or `CONVERT`. For example, `SELECT CAST(someFunction() as int)`.

## What conditions cause a DTO to be generated?
* When there are multiple select statements, DTOs will be generated for all results.
* When there are multiple columns in a select statement.

## What do functions return when there are no select statements?
* The number of records affected.

## Can I extend the generated class with my own functionality?
* Yes. The class and interface are generated as partials. Also, there are partial methods at the beginning and end of each function. For example, if your stored procedure name is "TaskGet", the following partial methods will be generated:
    * OnTaskGetBegin();
    * OnTaskGetEnd(result);
* Implement these partial methods in your partial class to be notified when the function call begins and ends. Notice that the result gets passed to the "end" function before being returned back to the caller. This allows you to do some cool things such as audit logging. Google "partial methods" for more info on how to implement these.