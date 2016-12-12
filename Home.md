#!/bin/bash

## Filter out warnings from the output of dialyzer.
## First it finds the warning section in the output, then reads a file
## containing the filters. Using those filters constructs a grep command
## then executes this command on the dialyzer warnings.
## If after this filtering there are still warnings present returns error,
## otherwise okka.

## Original file can have comments && empty lines
FILTER_FILE=priv/dialyzer_filter_lines.txt
## Filter out comments/empty lines, and store in this file temporarily
FILTER_INPUT=priv/dialyzer_filters.txt

DIALYZER_OUTPUT=dialyzer_output.txt
DIALYZER_WARNINGS=dialyzer_warnings.txt
FILTERED_WARNINGS=filtered_warnings.txt

## Get the dialyzer warning section from the dialyzer output
separate_dialyzer_warnings() {
    sed -e '1,/Proceeding with analysis../d' -e '/Unknown functions:$/,$d' $DIALYZER_OUTPUT > $DIALYZER_WARNINGS
}

## Creates the egrep command which will be used for filtering
create_grep_command() {
    RES="egrep -v '("
    export NOT_EMPTY=0
    ## Filter out empty lines and comments (^##.+$)
    ## with the following grep command, and store them in the temp file
    cat $FILTER_FILE | egrep -v '(^[[:space:]]*$|^##.+$)' > $FILTER_INPUT
    while read line; do
        export NOT_EMPTY=1
        ## convert the '|'s to '\|'s in the filter, as that will confuse egrep
        LINE2=`echo $line | sed "s/|/\\\|/g"`
        export RES="$RES$LINE2|"
    done < $FILTER_INPUT
    if [ $NOT_EMPTY == "1" ]; then
        RES="${RES%|}"
    fi
    RES="$RES)' $DIALYZER_WARNINGS"
    if [ $NOT_EMPTY == "1" ]; then
        echo $RES
    else
        echo "cat $DIALYZER_WARNINGS"
    fi
}

## At the end checks if after filtering there are still some warnings remaining
check_empty() {
    if [ "`wc -l $FILTERED_WARNINGS | awk '{print $1}'`" -eq "0" ]; then
        echo 0
    else
        echo 1
    fi
}

separate_dialyzer_warnings
CMD=`create_grep_command`
echo $CMD
eval ${CMD} > $FILTERED_WARNINGS

printf "\n\nCurrent dialyzer warnings...\n"
cat $FILTERED_WARNINGS
RESULT=`check_empty`
exit $RESULT
