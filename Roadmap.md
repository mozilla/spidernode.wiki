# Initial Goal

SpiderNode is [Node](https://github.com/nodejs/node/) running on top of
[SpiderMonkey](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey).
Its initial goal is to support [Positron](https://github.com/mozilla/positron)'s goal
to run the [Tofino](https://github.com/mozilla/tofino) browser interaction experiment.

# Milestones to Positron

## M1: Run Hello World Program **(DONE)**

Run a simple "Hello, World" program that exercises the V8 API.

This requires us to write a simple program that evaluates a script using the V8
API and then implement a shim (called SpiderShim) that translates just enough
V8 APIs to SpiderMonkey APIs in order to successfully run that program.

## M2: Link Node

Implement or stub all of the V8 methods that Node accesses in order to
successfully link Node against SpiderShim.

## M3: Run Tofino in Electron on SpiderNode

Run the Tofino app in a version of Electron that uses SpiderNode
to replace V8 with SpiderMonkey.

This requires creating a custom build of Electron that uses SpiderNode
and creating a branch of Tofino that uses that custom build of Electron.

It might only be feasible to get the main process working with SpiderNode
for this milestone, since the renderer process might be closely coupled
to V8.  But getting the main process working is still useful, as it'll
expose compatibility issues with SpiderShim.

## M4: Run Tofino in Positron

Run the Tofino app in a version of Positron that uses SpiderNode
to load the Electron initialization modules for the main process
and provide the Node APIs to that process.

This requires integrating SpiderNode into Positron and aligns with
[Positron's M4 milestone](https://github.com/mozilla/positron/wiki/Roadmap#m4-run-tofino).
