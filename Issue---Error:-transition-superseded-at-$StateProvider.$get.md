This issue tracker is for Bug Reports and Feature Requests only.
Please direct requests for help to StackOverflow.  See http://bit.ly/UIR-SOF for details.

This is a:

- [x] Bug Report
- [ ] Feature Request
- [ ] General Query 

My version of UI-Router is: (0.3.2)


# Bug Report

#### Current Behavior:

We keep getting the following error while trying to transition to parent state:
```
Error: transition superseded
    at $StateProvider.$get (angular-ui-router.js:2909)
    at Object.invoke (app.js?636301095644036900:2)
    at app.js?636301095644036900:2
    at Object.getService [as get] (app.js?636301095644036900:2)
    at angular-ui-router.js:3696
    at Object.invoke (app.js?636301095644036900:2)
    at app.js?636301095644036900:2
    at forEach (app.js?636301095644036900:1)
    at createInjector (app.js?636301095644036900:2)
    at doBootstrap (app.js?636301095644036900:1) "Possibly unhandled rejection: {}"
```

#### Expected Behavior:

UI-Router must transition to the specified state without any error / exception.

#### Link to Plunker that reproduces the issue:

http://bit.ly/UIR-Plunk




# Feature Request

(feature request here)




# General Query

Please direct general implementation questions to StackOverflow: 
http://stackoverflow.com/questions/ask?tags=angularjs,angular-ui-router

Please review the Sample Application which highlights common approaches:
https://github.com/ui-router/sample-app-ng1

- [ ] I have already asked my question on StackOverflow and nobody could answer the question

- [ ] I have already reviewed the sample application for examples of common approaches

- [ ] I believe my question can only be answered by the UI-Router maintainers


(general query here)
