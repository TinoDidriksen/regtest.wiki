Started from cmdline, GUI used from a browser. Can technically be run online anywhere, but is designed to be run offline locally.

* A list of corpora for this language/pair, where you can rerun the regression test for a given corpora and filter the output to a given corpora.
* Defaults to showing only entries for which the final result of the pipe changed, and defaults to focusing on the final change. The blue tabs means there's no change at this stage in the pipe, where red means a change happened.
* Every tab is clickable to see the output and potential diff of that stage of the pipe.
* Each input can have multiple gold outputs. If the result differs from last run, but differs because it has now become one of the other known gold results, it will be treated as not changed.
* The usual workflow is to read through the list, fix all the ones you can see misbehave, rerun the test and then accepting all changes.
* But if needed, changes can be accepted individually and even only up to a given stage. This is useful if you are working on the early stages of the pipe and know it will cause many changes down the line, but you also know up to that stage it really is better.

## Initial view

![000-initial-view](https://user-images.githubusercontent.com/5411013/107055447-9aed4980-67d1-11eb-926b-9440d0b27ce7.png)

## Changed Results

![010-changed-results](https://user-images.githubusercontent.com/5411013/107055513-ab052900-67d1-11eb-9acb-514f5e4ab658.png)

## First change

![020-first-change](https://user-images.githubusercontent.com/5411013/107055537-ae98b000-67d1-11eb-8bb6-a9e620d1f865.png)
