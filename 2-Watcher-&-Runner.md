Runners are responsible for executing SUnit tests in a specific context, for example local in your image or in smalltalkCI (other version/other dialect, headless). Tests can either be single classes or entire categories.

![UML Diagram of the runner](https://spee.ch/d/runner.png)

Watchers on the other hand recognize relevant changes in watched categories or classes and delegates running of tests towards one or more TestRunners

![UML Diagram of the watcher](https://spee.ch/8/watcher.png)