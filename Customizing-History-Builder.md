The collection of history data you see on a Case, Subcase, or Solution in Agent 5 is
all created by HistoryBuilder. This guide will detail the building blocks of object
history in Clarify, define the front end API, and show you how to customize history output and build history
for existing or custom objects.

## A History Foundation

 History for objects in the Clarify system are really just **Activity Entries**
 or records in the **act_entry** database table. Each entry documents an
 activity against an object. Each entry has a unique **act_code** which defines
 the documented event.

>When a Case is created an **act_entry** record is created with an
>**act_code** of **600** and the **act_entry2case** relation field is filled with
>the case **objid** value.

### Activity Codes

The activity entry's activity code uniquely identifies the event. You may have or want to create custom activity entries. Your Clarify admin should be able to help here. For more information on creating custom activity entry
 events check out see [Custom Events In Clarify/Dovetail](http://dovetailsoftware.com/clarify/gsherman/2012/09/13/custom-events-in-clarifydovetail-change-priority/)

### History Items

The entire goal of the History Builder is to transform activity entries into history items.

Here is a summary of the History Item model with comments about where the default values come from. There is more detail but this is the important stuff.

```cs
public class HistoryItem
{
  public string Id { get; set; } //object id
  public string Type { get; set; } //case|subcase|solution
  public DateTime When { get; set; } //act_entry.entry_time

  // GBST list "Activity Name" entry, by rank, for the act_entry.act_code
  public string Title { get; set; }

  public string Detail { get; set; } //act_entry.addln_info
  public string Internal { get; set; } //empty
  public HistoryItemEmployee Who { get; set; } //agent/contact details
}
```

The whole point of the History Builder is to support transforming this object into something more interesting for the events you wish to see in your object's history.

### ActEntry Template Policies

ActEntry Template Policies are code based ways to transform the default History Item values into more complicated presentations of the event which occurred.

In normal operation History Builder will only return history items for act entries which have a **ActEntry Template Policy**

#### Simple example

Let's take a look at an example of the simplest possible policy.

```cs
ActEntry(1000);
```

This is not a very interesting template. All it tells History Builder is that you care about activity entries with a act_code of `1000`.

We will look at more templates later in more detail showing how they are packaged and registered with History Builder.

## API

### Endpoint

Agent 5 has HistoryBuilder exposed as an endpoint:

`/core/history?Id=1234&Type=case`


This endpoint is typically called via AJAX request accepting JSON output.

### Arguments

The following two arguments are required.

##### Type

The type of object for which you are building history. Traditionally this is `case` or `subcase` or `solution`. Agent also supports history for `sitepart`.

You can get history for any `WorkflowObject` which Dovetail SDK has metadata about.

##### Id

The unique identifier of the object type whose history is being built.

#### Optional Arguments

The following are arguments which are not required.

##### Since

When you only want a partial list of history items you can specify an ISO DateTime argument titled **Since** e.g. `&Since=2014-08-05 16:54:21-05:00`. You will get back only history items which have occurred since that timestamp.

##### IsVerbose

Normally History Builder will only return history items for activity entries with act_codes which have templates defined.
If you want to get back History Items for all act_entries
add `&IsVerbose=true` to your query string.

### Output

```json
{
  'allActivitiesShown':true,
  'workflowObject':{'type':'case','id': '1234','isChild': false},
  'historyItems':[] //array of items defined above
}
```

It is up to the front end to render the output of each history item. Agent, on the client side, groups the history items by agent.

