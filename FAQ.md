# Frequently asked questions

## How are return types of functions generated?
* One select statement
    * Multiple columns
        * Without "TOP 1" clause
            * Returns IEnumerable&lt;T&gt; where T is a generated DTO object.
        * With "TOP 1" clause
            * Returns a single instance of a generated DTO object.
    * Single column
        * Without "TOP 1" clause
            * Returns IEnumerable&lt;T&gt; where T is a primitive matching the column data type.
        * With "TOP 1" clause
            * Returns a primitive that matches the column data type.
* Multiple select statements
    * Returns an object with properties named "Result", "Result2", "Result3", etc. All properties are IEnumerable&lt;T&gt; where T is a generated DTO.

## What conditions cause a DTO to be generated?
* When there are multiple select statements, DTOs will be generated for all results.
* When there are multiple columns in a select statement.

## What do functions return when there are no select statements?
* The number of records affected.