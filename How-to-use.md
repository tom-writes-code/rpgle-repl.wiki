REPL allows you to enter short snippets of RPG code into an interactive session and immediately evaluate the results. It achieves this by creating a temporary RPG program based on your snippet and dynamically inserting statements to record the values of variables as they change. After execution, the original snippet and stored results are displayed side-by-side.

This immediate feedback is extremely useful in helping developers become comfortable with unfamiliar concepts.

# Declaring variables

REPL supports both free and fixed format RPG, determining the type based on the first character of each line. Any line with a capital letter corresponding to a fixed format specification (`HFDICOP`) in the first column is treated as fixed format, otherwise free format is assumed.

Fixed format code is only partially supported, and will not be able to return the same level of feedback as free format code, as shown in the following example.

![Example showing the declaration of two variables in REPL - one using free format, and one using fixed format. The free format variable is evaluated, and the result is shown on screen. The fixed format variable cannot be evaluated.](https://github.com/tom-writes-code/rpgle-repl/blob/main/.github/readme-media/declaring-free-and-fixed-variables.png)

### Evaluation

After building a snippet, evaluation is triggered by taking `F11`. This will create, compile, and execute the evaluating program. If this is successful, the message `Program ran successfully` is shown on screen.

## Evaluation types

REPL will evaluate a variable whenever it is changed by a free format RPG statement. Values changed as part of a fixed format statement, or as part of an embedded SQL statement will not be evaluated.

In addition, REPL records how many times a loop was executed, and the SQL state and code after any SQL statement. In the case that a variable has been executed multiple times within a loop, each individual evaluation is shown.

![Example showing an evaluation of an SQL statement within a do-while loop. The number of times the loop was executed is shown, along with the value of the variable after each iteration. An SQL statement also shows the sql state and sql code.](https://github.com/tom-writes-code/rpgle-repl/blob/main/.github/readme-media/executing-loops-and-sql-statements.png)

Finally, REPL includes the ability to print and make assertions about local variables, using replPrint and replEquals. These also support certain built in functions to make it easy to check out any values within your code!
![Example showing replPrint and replEquals](https://github.com/tom-writes-code/rpgle-repl/assets/101675587/84cef604-fbec-4492-bd81-26a2bcab308f)

## Investigating problems

If REPL is unable to compile the evaluating program, the message `Module not created. F7 to check spool files, F17 to view generated source` is shown. A similar message is shown if the module compiles normally, but the program cannot be created.

![Example showing the on-screen message when code cannot be compiled. In this instance, the user has misspelt the name of a variable.](https://github.com/tom-writes-code/rpgle-repl/blob/main/.github/readme-media/unable-to-compile.png)

In this case, you will be directed to take `F7` to view the spool files to identify any problems. The spool files for compilation are named `REPL_SRC` and `REPL_MOD`.

Alternatively, taking `F17` will display the temporary source generated for the evaluating program. This help to identify if the problem is within the snippet, or if REPL has introduced a coding defect while creating the evaluating program.

## Setting Control statements

REPL provides a single default control statement of `ctl-opt;`, with no options specified. In order to keep the code sequence compliant around the framework code injected by REPL, this can only be changed via a pop-up available under `F16`.

![Image of Control Statement edit pop-up with default text](https://user-images.githubusercontent.com/101675587/166953242-ef1f0154-5c10-46f4-8dd3-ff630d9042a5.png)

Users may edit the control statement for this snippet only, or may also overwrite their personal default control statement. This may be useful in organisations where separate developers or teams regularly use different control statements (perhaps to specify certain binding directories).

The available options on screen are:
* `F7=System default` - restore the control statement on screen to the system default, `ctl-opt;`
* `F8=My default` - restore the control statement on screen to the user's default. If the user does not have a default, the system default is used instead
* `F10=Save` - save the on-screen control statement to the current snippet
* `F11=Save as default` - save the on-screen control statement to the current snippet, and also set this control statement to be this user's default
* `F12=Cancel` - do not change the current snippet control statement

Control statements are saved with the snippet, and so are loaded back into the session with the snippet. The order of hierarchy for using snippets is:
1. The control statement associated with this snippet
2. The control statement associated with this user
3. The system default control statement

### Changing the system default

A maximum of a three-line system default control statement can be set using the following SQL statement - simply replace the lines as required:
```
INSERT INTO REPLSRC (LINE_NUMBER, CODE, SOURCE_TYPE)
VALUES
  (1, 'ctl-opt', 'control'),
  (2, 'datedit(*ymd)', 'control'),
  (3, 'bnddir(''MYDIR'');', 'control')
```

## Binding service programs

REPL can be used to bind in a service program as an easy way to access exported procedures. To help with this, reference source can be included using `/copy <library>/<file>,<member>` or `/include <library>/<file>,<member>`.

![Example showing a reference source being included in the snippet with a procedure declared in the prototype being called.](https://github.com/tom-writes-code/rpgle-repl/blob/main/.github/readme-media/adding-reference-source.png)

If reference source is included, REPL will assume that a service program should be bound, and will attempt to find a service program in the libary list with the same name as the member. If no such service program is found, the `CRTPGM` command will be shown, prompting the user to replace or remove the service program.

Alternatively, `F23` can be used to access the `CRTSQLRPGI` and `CRTPGM` commands to allow amendments before submitting them.

## Debug mode

Sometimes it is useful to add a breakpoint to be able to debug the evaluating program. This may be especially true for stepping through calls to exported procedures in bound service programs. To do this, the create, compile and execute function provided by `F11` can be broken down:

1. Take `F10` to create and compile the evaluating program
2. Take `F2` to start a debug session over the evaluating program
3. Place all required breakpoints, and return to REPL with `F12`
4. Execute the current evaluating program by taking `F12`

![Example showing a simple snippet and the corresponding debug session](https://github.com/tom-writes-code/rpgle-repl/blob/main/.github/readme-media/debug-session.png)

## Bash Script

Coming soon...