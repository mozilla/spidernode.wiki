# Initial Goal

SpiderNode is [Node](https://github.com/nodejs/node/) running on top of
[SpiderMonkey](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey).
Its initial goal is to support [Positron](https://github.com/mozilla/positron).

# Milestones to Positron

## M1: Run Hello World Program **(DONE)**

Run a simple "Hello, World" program that exercises the V8 API.

This requires us to write a simple program that evaluates a script using the V8
API and then implement a shim (called SpiderShim) that translates just enough
V8 APIs to SpiderMonkey APIs in order to successfully run that program.

## M2: Link Node

Implement or stub all of the V8 methods that Node accesses in order to
successfully link Node against SpiderShim.

## M3: Pass Node Test Suite

Pass all or some relevant portion (TBD) of the Node test suite, such that
we're confident that we've implemented the necessary functionality to run
Node on SpiderMonkey.

## M4: Support Mozilla Application

Make it possible to load Node in a Mozilla application, so Positron can
load it and use it to load the Electron initialization modules (which then load
an Electron app).
