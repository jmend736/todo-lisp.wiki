#Example Task File

__Field Delimiter__: `#!`

__Task Separator__: `--BEGIN--`

```
8h, 8h, 5h, 3h, 2h, 0h, 0h #! 03h-15m #! 45m-every-09h

--BEGIN--

1 #! task 1 depends on task 2  #! 1958-09-09-11-58 #! 11d-22h-63m #! 2
2 #! task 2 depends on nothing #! 1958-09-09-01-40 #! 00d-00h-30m #!

```

#Schema

Each line represents either: 

1. A [[schedule-option|Task-File-Schema#schedule-option]]

2. A [[task|Task-File-Schema#task]]

3. A [[task-separator|Task-File-Schema#task-separator]]

For schedule-options and tasks, their individual fields are separated by a configurable `[DELIM]` string. 


__Lines with only whitespace are ignored.__

##schedule-option

A schedule-option corresponds to a [[schedule-option as described in the task schema|Task-Schema#schedule-options]].

```
 <hours-per-day> [DELIM] <time-per-task> [DELIM] <break-interval> 
```

###Example
`[DELIM]` = `#!`

```
8h, 8h, 5h, 3h, 2h, 0h, 0h #! 03h-15m #! 45m-every-09h
```

##task

A task corresponds to a [[task as described in the task schema|Task-Schema#individual-task]]. 

```
 <id> [DELIM] <description> [DELIM] <deadline> [DELIM] <duration> [DELIM] <dependencies>
```

###Example

`[DELIM]` = `#!`

```
1 #! task 1 depends on task 2  #! 1958-09-09-11-58 #! 11d-22h-63m #! 2
```

##task-separator

A task-separator denotes separates the schedule-option lines from the task lines. __Before__ the parser encounters the task-separator, it will only attempt to parse __schedule-option__ lines. The parser will switch to only parsing __task__ lines only __after__ it encounters the __task-separator__. 

In [[the example file|Task-File-Schema#example-task-file]] at the top of the page, only __schedule-options__ are parsed before `--BEGIN--` and only __tasks__ are parsed __after__ `--BEGIN--`. 


#Reader:Read-Tasks

Use `reader:read-tasks` in `file-reader.scm` in order to parse a task file. It's first argument is the file name of the task file, the second argument is the field delimiter, and the third argument is the task separator. 

##Example

We'll use [[the example file|Task-File-Schema#example-task-file]], and call it `test.txt`

```scheme
(reader:read-tasks "test.txt" "#!" "--BEGIN--")

;Value 37: ((options "8h, 8h, 5h, 3h, 2h, 0h, 0h" "03h-15m" "45m-every-09h") (task "1" "task 1 depends on task 2" "1958-09-09-11-58" "11d-22h-63m" "2") (task "2" "task 2 depends on nothing" "1958-09-09-01-40" "00d-00h-30m" ""))
```

##Success Case 

If the file is well formed, the function will return a list of the validated schedule option and task lines, as seen above. Evaluate the `car` of each nested list to see if it's an `option` or a `task`. 

##Failure Case 

If one of the lines in the file isn't well formed, the function will return an error object. An error object is a list of:

```scheme
('reader-error <line-number> <error-type> <line-content>
```

`<line-number>` - the line number of the malformed line

`<error-type>` - lets you know which field in the line was malformed, or `'error:length` if the wrong number of fields are present. 

List of errors: 

```scheme
;;task errors 
(define parser:error:length 'error:length)
(define parser:error:id 'error:id)
(define parser:error:duration 'error:duration)
(define parser:error:deadline 'error:deadline)
(define parser:error:description 'error:description)
(define parser:error:dependencies 'error:dependencies)

;;schedule-option errors 
(define parser:error:hours-per-day 'error:hours-per-day)
(define parser:error:time-per-task 'error:time-per-task)
(define parser:error:break-interval 'error:break-interval)
```

`<line-content>` - the malformed lined itself 

###Example

Note the lack of a `-` in the second field of the `1`th line. 

New `test.txt`: 

```

8h, 8h, 5h, 3h, 2h, 0h, 0h #! 03h15m #! 45m-every-09h

--BEGIN--

1 #! task 1 depends on task 2  #! 1958-09-09-11-58 #! 11d-22h-63m #! 2
2 #! task 2 depends on nothing #! 1958-09-09-01-40 #! 00d-00h-30m #!

```

```scheme
(reader:read-tasks "test.txt" "#!" "--BEGIN--")
;Value 38: (reader-error 1 error:time-per-task "8h, 8h, 5h, 3h, 2h, 0h, 0h #! 03h15m #! 45m-every-09h")
```
This lets the user know that the `time-per-task` field of line `1` of `test.txt` is malformed.  