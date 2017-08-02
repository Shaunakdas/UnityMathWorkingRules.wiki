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

# Setup
## Setting of analytics id
- BaseElement { int analyicsId = 0;void setAnalyticsId();}
- Element 

Element(row_node){ analyticsId = HTMLAttr(row_node,analytics_id);}

setAnalyticsId(){if (analyticsId !=null){analyticsId = getSiblingIndex();}}

## AnalyticsEvent class
- Event ActionEvent
- Entity TriggerEntity
- int TriggerEntityId
- Time
## UserAction static class
- List<AnalyticsEvent> EventList;
- void addUserEvent(Entity,int Entity_analytics_id,Event,Time){ 
AnalyticsTracker.addEvent(*same);
EventList.Add( new AnalyticsEvent(*same));
}
## Adding User Action into AnalyticsTracker Class
## Question Class, Option Class 
## Adding Question List To Line, Option List to Question
## 