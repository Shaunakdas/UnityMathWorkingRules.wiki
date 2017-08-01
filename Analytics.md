# Types of Actions
## User Actions
### Visibility 
Event: StartRequest,Start,Visible,VisibilityEnd,EndRequest,End

Entity: Body,Paragraph,Line

### QuestionAttempt
Event: Activated,Attempted,CorrectAnswered,IncorrectAnswered,Corrected,Deactivated

Entity: Question,Option

### Pause
Event: Pause,Error,Crashed,Exited,Restarted

Entity: Question

### API
Event: RequestStart,ResponseReceived,ResponseFailed,ResponseTimeout

Entity: API

### AnalyticsObject
(Entity_id,Entity_type, Event_Type, Time)