# Initial Goal

SpiderNode is [Node](https://github.com/nodejs/node/) running on top of [SpiderMonkey](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey). Its initial goal is to support [Positron](https://github.com/mozilla/positron)'s goal to run the [Tofino](https://github.com/mozilla/tofino) browser interaction experiment.

# Milestones to Positron

## M1: Hello, World! **(DONE)**

Run a simple "Hello, World!" program that exercises the V8 API on SpiderMonkey.

This entails writing a simple program that evaluates a script using the V8 API and then implementing a shim called SpiderShim that translates just enough V8 APIs to SpiderMonkey APIs in order to successfully run that program.

## M2: Link Node **(IN PROGRESS)**

Implement or stub all of the V8 methods that Node references in order to successfully link Node against SpiderShim.

This is a prerequisite for anything else we do, since we can't test SpiderShim against Node test suites nor use it to run Node programs like Electron if we can't link the Node executable.

## M3: Run Tofino in Electron on SpiderNode **(NEEDS INVESTIGATION)**

Run Tofino's main process in a version of Electron that uses SpiderNode to replace V8 with SpiderMonkey.

This requires us to create a custom build of Electron that uses SpiderNode in place of regular Node and create a branch of Tofino that uses that custom build of Electron.

This milestone needs further investigation, because it isn't clear that it's the best next step to get Tofino running in Positron. Trying it will reveal limitations in SpiderNode, and getting it to work might help get Tofino's main process working in Positron (while making Positron's process model more similar to Electron's). But there may be faster and more direct ways to reach that goal.

## M4: Run Tofino in Positron

Run Tofino in a version of Positron that uses SpiderNode to provide Node APIs to Electron and Tofino modules.

This entrains integrating SpiderNode into Positron and aligns with
[Positron's M4 milestone](https://github.com/mozilla/positron/wiki/Roadmap#m4-run-tofino).
