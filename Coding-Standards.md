We would like to maintain similarity in the conventions followed by the existing VB battleship program that we received and the C# that we are creating.

**Comment conventions**

* `<summary> ... </summary>` within comments above each method to explain what the method is doing. 
* Further comments may be included above specific lines where the action performed by the line may not be clear.

- We chose this method to allow our project to be consistent with the project that we were given. the summaries allow us to clearly explain what a method is doing while any lines that may be confusing are clarified with their own comments.

**Indent style conventions**

* Allman brace convention
```
if ( )
{
  doSomething();
  doSomethingElse();
}
```
- We chose this method because we believe that it allows for the most readability and clarity and is a method that we are familiar with using. We also considered the K&R method which looks like;

```
if ( ) {
   doSomething();
}
```

but we decided against this because of the fact that this method seems less readable to us.

**Naming conventions**

* We will use camelCase for variables
* Constants will be in capital letters with the '_' symbol denoting space.
* Methods & Classes will be in PascalCase

- We chose these conventions because they are what we are most familiar with.