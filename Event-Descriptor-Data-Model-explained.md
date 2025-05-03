The Event Descriptor is used to globally configure your event in Voxxrin.

Its main objective is to provide **clear documentation for Event Organizers**, so that they can configure their event as effectively as possible in Voxxrin

This data is generally supplied when your **event is crawled**: 
- Either **"automatically"**, when the crawler you are using is able to fetch the information from your site, from an API, etc.
- Or in the **crawler configuration** when the information required cannot be retrieved by any automated means.

The purpose of this page is to **exhaustively** list and explain all the properties of the Event Descriptor, without necessarily specifying whether the data is retrieved **automatically or not** (as this will depend on the implementation of each crawler).

## Event Descriptor Data Sample

<details>
  <summary>Devoxx BE 2023 Event Descriptor Sample</summary>

```json
{
  "eventFamily": "devoxx",
  "title": "Devoxx Belgium 2023",
  "headingTitle": "Devoxx Belgium 2023",
  "description": null,
  "timezone": "Europe/Brussels",
  "peopleDescription": null,
  "websiteUrl": "https://devoxx.be",
  "location": {
    "country": "Belgium",
    "city": "Antwerp"
  },
  "keywords": [ "Devoxx", "Java", "AI", "Cloud", "Big data", "Web", "Spring Boot", "Microservices", "Kubernetes", "Docker", "Serverless", "Architecture", "Security", "Performance", "Reactive", "Functional" ],
  "start": "2023-10-02",
  "end": "2023-10-06",
  "days": [
    { "id": "monday", "localDate": "2023-10-02" },
    { "id": "tuesday", "localDate": "2023-10-03" },
    { "id": "wednesday", "localDate": "2023-10-04" },
    { "id": "thursday", "localDate": "2023-10-05" },
    { "id": "friday", "localDate": "2023-10-06" }
  ],
  "infos": {
    "eventDescription": "Kinepolis Antwerp",
    "venuePicture": "https://devoxx.be/wp-content/uploads/2023/08/kinepolis.jpeg",
    "address": "Groenendaallaan 394, 2030 Antwerpen",
    "floorPlans": [
      { "label": "Cinema Rooms", "pictureUrl": "https://s3-eu-west-1.amazonaws.com/voxxeddays/webapp/images/95c4e19e-858d-4f18-a980-1df451a089d0.jpg" },
      { "label": "Exhibition hall", "pictureUrl": "https://s3-eu-west-1.amazonaws.com/voxxeddays/webapp/images/1737f8b6-b396-450b-a087-097535488078.jpg" }
    ]
  },
  "socialMedias": [
    {"type": "website", "href": "https://devoxx.be/"},
    {"type": "twitter", "href": "https://twitter.com/devoxx"},
    {"type": "mastodon", "href": "https://mastodon.social/@devoxx"},
    {"type": "instagram", "href": "https://www.instagram.com/devoxxbe/"},
    {"type": "youtube", "href": "https://www.youtube.com/@DevoxxForever"},
    {"type": "facebook", "href": "https://www.facebook.com/devoxxcom"},
    {"type": "linkedin", "href": "https://www.linkedin.com/company/9185591"},
    {"type": "flickr", "href": "https://www.flickr.com/photos/bejug/albums"},
    {"type": "github", "href": "https://github.com/devoxx"}
  ],
  "sponsors": [
    {
      "type": "Platinium", "typeColor": "#E5E4E2", "typeFontColor": "black",
      "sponsorships": [
        {"name": "ING", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/INGLogo.jpg", "href": "https://www.ing.be/en/retail"},
        {"name": "Jetbrains", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/jetbrains.jpg", "href": "https://www.jetbrains.com/"},
        {"name": "AWS", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/07/aws.jpg", "href": "https://aws.amazon.com/"},
        {"name": "Google Cloud", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/07/GoogleCloud.jpg", "href": "https://cloud.google.com/"},
        {"name": "Oracle", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/09/Oracle.jpg", "href": "https://www.oracle.com/java/"}
      ]
    }, {
      "type": "Gold", "typeColor": "#ffd700",
      "sponsorships": [
        { "name": "IO Digital", "href": "https://www.iodigital.com/nl", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/io.jpg" },
        { "name": "Smals", "href": "https://www.smals.be/nl", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/smalict.jpg" },
        { "name": "DXC", "href": "https://dxc.com/us/en", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/dxctechnology.jpg" },
        { "name": "Red Hat", "href": "https://www.redhat.com/en", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/RedHat.jpg" },
        { "name": "Sonarsource", "href": "https://www.sonarsource.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/sonar.jpg" },
        { "name": "Splunk", "href": "http://www.splunk.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/splunk-2023.jpg" },
        { "name": "VMWare Tanzu", "href": "https://tanzu.vmware.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/07/VMWare.jpg" },
        { "name": "Gitlab", "href": "https://gitlab.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/08/GitLab.jpg" }
      ]
    }, {
      "type": "Silver", "typeColor": "#c0c0c0",
      "sponsorships": [
        { "name": "Infosupport", "href": "https://www.infosupport.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/infisupport.jpg" },
        { "name": "Redis", "href": "https://redis.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/redis.jpg" },
        { "name": "Gatling", "href": "https://gatling.io/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/gatling.jpg" },
        { "name": "Vaadin", "href": "https://vaadin.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/vaadin.jpg" },
        { "name": "Couchbase", "href": "https://www.couchbase.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/couchbase.jpg" },
        { "name": "Netcompany", "href": "https://www.netcompany-intrasoft.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/netcompany.jpg" },
        { "name": "Klarrio", "href": "https://www.klarrio.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/kalrrio.jpg" },
        { "name": "Azul", "href": "https://www.azul.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/azul.jpg" },
        { "name": "Arhs", "href": "https://www.arhs-group.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/arngroup.jpg" },
        { "name": "ASML", "href": "http://www.asml.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/asml.jpg" },
        { "name": "Contrast Security", "href": "http://www.contrastsecurity.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/Contrast.jpg" },
        { "name": "Apryse", "href": "http://www.apryse.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/apryse.jpg" },
        { "name": "Trend Miner", "href": "https://www.trendminer.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/08/TrendMiner.jpg" },
        { "name": "Bellsoft", "href": "https://bell-sw.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/09/bellsoft.jpg" }
      ]
    }, {
      "type": "Bronze", "typeColor": "#cd7f32",
      "sponsorships": [
        { "name": "Continuum", "href": "https://www.continuum.be/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/continuum.jpg" },
        { "name": "XPlore Group", "href": "https://www.xploregroup.be/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/xploregroup.jpg" },
        { "name": "Tobania", "href": "https://www.tobania.be/en-gb/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/tobania.jpg" },
        { "name": "Sofico", "href": "https://www.sofico.global/en", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/sofico.jpg" },
        { "name": "Atomicjar", "href": "https://www.atomicjar.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/08/AtomicJar.jpg" },
        { "name": "Payara", "href": "https://www.payara.fish/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/payara.jpg" },
        { "name": "Mateco", "href": "http://mateco-it.be/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/mateco.jpg" },
        { "name": "Cheops", "href": "https://www.cheops.com/en/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/cheops.jpg" },
        { "name": "Sourcegraph", "href": "https://about.sourcegraph.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/sourcegraph.jpg" },
        { "name": "Gradle", "href": "https://gradle.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/08/gradle.jpg" },
        { "name": "ACA Group", "href": "https://www.acagroup.be/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/acagroup.jpg" },
        { "name": "Oniryx", "href": "https://oniryx.be/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/oniryx.jpg" },
        { "name": "Axxes", "href": "https://www.axxes.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/axxes.jpg" },
        { "name": "Positive Thinking company", "href": "https://positivethinking.tech/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/07/PositiveThinkingCompany.jpg" }
      ]
    }, {
      "type": "Registration partner", "typeColor": "#165CE3",
      "sponsorships": [
        { "name": "Swicket", "href": "https://swicket.io/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/swicket-300x189.jpg" },
        { "name": "Clever cloud", "href": "https://www.clever-cloud.com/en/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/clevercloud-300x189.jpg" }
      ]
    }, {
      "type": "Friends", "typeColor": "#008000",
      "sponsorships": [
        { "name": "Voxxed", "href": "https://voxxeddays.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/voxxed.jpg" },
        { "name": "BE JuG", "href": "https://www.meetup.com/belgian-java-user-group/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/BeJUG.jpeg" },
        { "name": "Brussels JUG", "href": "https://www.meetup.com/brujug/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/BruJUG.jpg" },
        { "name": "jobrunr", "href": "https://www.jobrunr.io/en/?tab=developer", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/Jobrunr.jpg" },
        { "name": "Timefold", "href": "https://timefold.ai/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/timefold.jpg" }
      ]
    }
  ],
  "features": {
    "favoritesEnabled": true,
    "roomsDisplayed": true,
    "remindMeOnceVideosAreAvailableEnabled": false,
    "showInfosTab": true,
    "hideLanguages": [],
    "showRoomCapacityIndicator:": false,
    "ratings": {
      "scale": {
        "enabled": true,
        "icon": "star",
        "labels": [
          "There are rooms for improvement",
          "Talk was OK",
          "Good talk",
          "Great talk",
          "Amazing talk"
        ]
      },
      "bingo": {
        "enabled": true,
        "isPublic": false,
        "choices": [
          { "id": "1", "label": "Difficult to understand" },
          { "id": "2", "label": "Too fast" },
          { "id": "3", "label": "Not enough demos/samples" },
          { "id": "4", "label": "Complicated" },
          { "id": "5", "label": "Too slow" },
          { "id": "33", "label": "Learned something new" },
          { "id": "56", "label": "This was fun!" },
          { "id": "68", "label": "Very interesting" },
          { "id": "85", "label": "Awesome content" },
          { "id": "90", "label": "Really enjoyed this" },
          { "id": "95", "label": "Amazing speaker" },
          { "id": "100", "label": "A new Devoxx Rock Star is born" },
          { "id": "105", "label": "Venkat in the making" }
        ]
      },
      "free-text": {
        "enabled": false,
        "maxLength": 400
      },
      "custom-scale": {
        "enabled": false,
        "choices": [
          { "id": "happy", "icon": "happy" },
          { "id": "sad", "icon": "sad" }
        ]
      }
    },
    "topRatedTalks": {
      "minimumNumberOfRatingsToBeConsidered": 10,
      "minimumAverageScoreToBeConsidered": 3,
      "numberOfDailyTopTalksConsidered": 10
    },
    "recording" {
      "platform": "youtube",
      "youtubeHandle": "DevoxxForever",
      "ignoreVideosPublishedAfter": "2023-10-10",
      "notRecordedFormatIds": ["954", "968", "984"]
    }
  },
  "logoUrl": "https://devoxx.be/wp-content/uploads/2019/05/DEVOXX-Name-Only-TransparentBackground.png",
  "backgroundUrl": "https://devoxx.be/wp-content/uploads/2023/06/time-min.jpg",
  "theming": {
    "colors": {
      "secondaryContrastHex": "#FFFFFF",
      "tertiaryHex": "#202020",
      "tertiaryContrastHex": "#FFFFFF",
      "secondaryHex": "#3880FF",
      "primaryHex": "#F78125",
      "primaryContrastHex": "#FFFFFF"
    }
  },
  "supportedTalkLanguages": [
    { "id": "en", "themeColor": "#165CE3", "label": "EN" }
  ],
  "rooms": [
    { "id": "1160", "title": "Room 4" },
    { "id": "1159", "title": "Room 5" },
    { "id": "1158", "title": "Room 6" },
    { "id": "1156", "title": "Room 8" },
    { "id": "1155", "title": "Room 9" },
    { "id": "1157", "title": "Room 7" },
    { "id": "1151", "title": "BOF 1"  },
    { "id": "1152", "title": "BOF 2"  },
    { "id": "1161", "title": "Room 3" },
    { "id": "1154", "title": "Room 10"}
  ],
  "talkTracks": [
    { "id": "1251", "themeColor": "#AFA003", "title": "Architecture" },
    { "id": "1252", "themeColor": "#1246B0", "title": "Data & AI" },
    { "id": "1254", "themeColor": "#BF5C57", "title": "Build & Deploy" },
    { "id": "1701", "themeColor": "#7B4A4A", "title": "Development Practices" },
    { "id": "2754", "themeColor": "#C30000", "title": "Java" },
    { "id": "2758", "themeColor": "#4D9E5E", "title": "Mind the Geek" },
    { "id": "2760", "themeColor": "#B076BA", "title": "UI & UX" },
    { "id": "1256", "themeColor": "#6441CA", "title": "Server Side Java" },
    { "id": "1255", "themeColor": "#147D73", "title": "Security" },
    { "id": "1253", "themeColor": "#9F0E3A", "title": "People & Culture" }
  ],
  "talkFormats": [
    { "id": "951", "title": "Conference", "duration": "PT50m", "themeColor": "#165CE3" },
    { "id": "959", "title": "Deep Dive", "duration": "PT180m", "themeColor": "#165CE3" },
    { "id": "968", "title": "Hands-on Lab", "duration": "PT180m", "themeColor": "#EA7872" },
    { "id": "957", "title": "Tools-in-Action", "duration": "PT30m", "themeColor": "#935A59" },
    { "id": "984", "title": "Hands-on Lab", "duration": "PT120m", "themeColor": "#3EDDEF" },
    { "id": "954", "title": "BOF", "duration": "PT60m", "themeColor": "#69BE72" },
    { "id": "68051", "title": "Keynote", "duration": "PT45m", "themeColor": "#165CE3" },
    { "id": "955", "title": "Keynote", "duration": "PT20m", "themeColor": "#EA7872" },
    { "id": "1005", "title": "Lunch talk", "duration": "PT45m", "themeColor": "#3EDDEF" },
    { "id": "956", "title": "Closing keynote", "duration": "PT45m", "themeColor": "#3EDDEF" }
  ]
}
```

</details>

# Fields documentation

By default, consider that every fields described below will have to be defined, except if explicitely noted as a facultative field.

Note also that a **[*]** in front of the field will mean the field is **mandatory**.

## Event Family

Event Family is a concept used for events behind a Franchise, so that Organizers' rights/access management can be shared across multiple events at once.

### /eventFamily [*]

Put the name of your event family here.

This name can only be configured at the Crawler level by **Voxxrin Administrators**: as an Organizer, you shouldn't be in control of it.


## Editorial description of the Event

All these properties are intended to provide high-level informations for your event, generally displayed on the Event List selector home screen.

### /title [*]

```
  "title": "Devoxx Belgium 2023",
```

Long title of your event.  
This title is used on the Events list screen.

Even if this is the "long form" of the title, be aware that this title might be "cut" with an `overflow:ellipsis` if this is too long to be displayed on the user's screen.

<img width="300" alt="Event title example" src="https://github.com/voxxrin/voxxrin3/assets/603815/e2f0003e-82a0-4c48-a32e-ee6b833910e1">


### /headingTitle [*]

```
  "headingTitle": "Devoxx BE '23",
```

Shorter title of your event.  
This title is used on the header of the schedule, or to group your talks per event (on talks feedbacks screen for instance)


<img width="300" alt="Event headingTitle example on event selector screen" src="https://github.com/voxxrin/voxxrin3/assets/603815/06ba1039-2463-4179-8d8d-c8da03fcfcf2">
<img width="300" alt="Event headingTitle example on talks with feedbacks screen" src="https://github.com/voxxrin/voxxrin3/assets/603815/114f832b-650b-4eae-9bca-36191531c9cf">


### /headingSubTitle

```
  "headingTitle": "Devoxx France 2025",
  "headingSubTitle": "16-18 avril 2025",
```

Level 2 title displayed on the header of your event.  

<img width="300" alt="Event heading with a sub-title" src="https://github.com/user-attachments/assets/abec7651-19f6-49db-98a5-e5ee68e0a126">


### /description

```
  "description": "Premier Java-centric conference driving innovation and fostering developer connections.",
```

Short description of the event, which is going to be shown on event selector screen.  
You can leave this field empty (_null_): in that case, nothing will be displayed.

<img width="300" alt="Event description shown on event selector page" src="https://github.com/voxxrin/voxxrin3/assets/603815/5750da6d-5102-4e17-a3e7-3e5f20c63508">

### /timezone [*]

```
  "timezone": "Europe/Brussels",
```

Timezone which is going to be mostly everywhere on the schedule whenever it comes to displaying Dates & Times in the event's local timezone.

<img width="300" alt="Timezone_used_under_the_hood" src="https://github.com/voxxrin/voxxrin3/assets/603815/fefcd9b9-7f1d-445b-9a6e-0cd50c70d572">

### /peopleDescription

```
  "peopleDescription": "3200+ attendees",
```

Small description about attendees (like, number of attendees) which are going to be displayed on pinned events on event selector screen.  
You can leave this field empty (_null_): in that case, the icon will not be displayed.

<img width="300" alt="People_description" src="https://github.com/voxxrin/voxxrin3/assets/603815/597883b8-34ab-47b8-8aaf-f79edced0401">


### /websiteUrl [_deprecated_]

```
  "websiteUrl": "https://devoxx.be",
```

Website which is going to be used when clicking on the event list.

This field has been **deprecated** in favour of /socialMedias[type='website'] entry.


### /location

```
  "location": {
    "country": "Belgium",
    "city": "Antwerp",
    "address": "Groenendaallaan 394, 2030 Antwerpen",
  },
```

Event's (geographical) location that is going to be displayed on event selector screen.

<img width="300" alt="Event_location" src="https://github.com/voxxrin/voxxrin3/assets/603815/dba795fd-378b-4076-bf12-b47f6421f201">

These informations will also be displayed on your Event's Infos tab.

<img width="300" alt="Address_in_Infos_tab" src="https://github.com/voxxrin/voxxrin3/assets/603815/0fb2f8f5-d9b5-4c9d-895f-7a5ab1f7d937">



### /keywords

```
  "keywords": [ "Antwerp", "Devoxx", "Java", "AI", "Cloud", "Big data", "Web", "Spring Boot", "Microservices", "Kubernetes", "Docker", "Serverless", "Architecture", "Security", "Performance", "Reactive", "Functional" ],
```

List of keyword that might be used when searching for events.

<img width="300" alt="Searching for keywords" src="https://github.com/voxxrin/voxxrin3/assets/603815/5c55b06b-1539-4e36-90a6-a2e8a9473c8f">


### /start & /end [*]

```
  "start": "2023-10-02",
  "end": "2023-10-06",
```

Event start & end local dates (in the `yyyy-mm-dd` format) which is going to be displayed on event selector screen.

**Important note**: make it consistent with `/days` field below.  
_We're **not** "calculating" these fields (from `/days`) in case we have an event covering multiple days that are not having any Voxxrin schedule (it can happen, for instance, that we have an event from thursday to saturday, with special event not requiring a voxxrin schedule on saturday)._

<img width="300" alt="Event start/end fields" src="https://github.com/voxxrin/voxxrin3/assets/603815/171c734f-7813-4c7d-a41f-012f95b77b2a">


### /days [*]

```
  "days": [
    { "id": "monday", "localDate": "2023-10-02" },
    { "id": "tuesday", "localDate": "2023-10-03" },
    { "id": "wednesday", "localDate": "2023-10-04" },
    { "id": "thursday", "localDate": "2023-10-05" },
    { "id": "friday", "localDate": "2023-10-06" }
  ],
```

List of day identifiers which are going to be used on the schedule.

`id` field needs to be unique (across the event) and will be used as a URL path parameter (don't put fancy characters in it).  
`localDate` field is a `yyyy-mm-dd` formatted local date representing the day of the event in the configured event's Timezone

**Important note**: you will have a different day selector whether we're on a single day (no day selector) or a multi-day event.

<img width="300" alt="Multi-days_event" src="https://github.com/voxxrin/voxxrin3/assets/603815/64b90968-3d7c-4929-b048-4f15f6005efa">

<img width="300" alt="Single-day_event" src="https://github.com/voxxrin/voxxrin3/assets/603815/12cca283-7064-4370-be8f-744c534d8cc5">

## Information about the event for attendees

Most of information in this section is linked to the Event's Infos tab.  
**Important note**: in order to show this Infos tab, you will need to enable **[/features/showInfosTab](#featuresshowinfostab) feature flag**.

### /infos/eventDescription [_deprecated_]

**Please don't use this deprecated field**, use [/description](#description) instead.

### /infos/venuePicture [_deprecated_]

**Please don't use this deprecated field**, use [/infos/floorPlans](#infosfloorplans) instead.

### /infos/floorPlans

```
  "infos": {
    ...
    "floorPlans": [
      { "label": "Cinema Rooms", "pictureUrl": "https://s3-eu-west-1.amazonaws.com/voxxeddays/webapp/images/95c4e19e-858d-4f18-a980-1df451a089d0.jpg" },
      { "label": "Exhibition hall", "pictureUrl": "https://s3-eu-west-1.amazonaws.com/voxxeddays/webapp/images/1737f8b6-b396-450b-a087-097535488078.jpg" }
    ],
    ...
  }
```

List of plans for your events, showing your rooms, sponsors, and venue.

<img width="300" alt="Floor Plans" src="https://github.com/user-attachments/assets/138fca43-80df-4eb9-af6c-1da5273c3d3d">


### /infos/socialMedias

```
  "infos": {
    ....
    "socialMedias": [
      {"type": "website", "href": "https://devoxx.be/"},
      {"type": "twitter", "href": "https://twitter.com/devoxx"},
      {"type": "mastodon", "href": "https://mastodon.social/@devoxx"},
      {"type": "instagram", "href": "https://www.instagram.com/devoxxbe/"},
      {"type": "youtube", "href": "https://www.youtube.com/@DevoxxForever"},
      {"type": "facebook", "href": "https://www.facebook.com/devoxxcom"},
      {"type": "linkedin", "href": "https://www.linkedin.com/company/9185591"},
      {"type": "flickr", "href": "https://www.flickr.com/photos/bejug/albums"},
      {"type": "github", "href": "https://github.com/devoxx"}
    ],
    ....
  }
```

List of Social medias URLs used for your event.  
Currently supported social media types are described [in SocialMediaType utility type](https://github.com/voxxrin/voxxrin3/blob/main/shared/type-utils.d.ts#L15).  


<img width="300" alt="Event_social_medias" src="https://github.com/voxxrin/voxxrin3/assets/603815/dcb0d8a3-5161-45a1-b261-45dbd9550c7a">


### /infos/sponsors

```
  "infos": {
    ....
    "sponsors": [
      {
        "type": "Platinium", "typeColor": "#E5E4E2", "typeFontColor": "black",
        "sponsorships": [
          {"name": "ING", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/INGLogo.jpg", "href": "https://www.ing.be/en/retail"},
          {"name": "Jetbrains", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/jetbrains.jpg", "href": "https://www.jetbrains.com/"},
          {"name": "AWS", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/07/aws.jpg", "href": "https://aws.amazon.com/"},
          {"name": "Google Cloud", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/07/GoogleCloud.jpg", "href": "https://cloud.google.com/"},
          {"name": "Oracle", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/09/Oracle.jpg", "href": "https://www.oracle.com/java/"}
        ]
      }, {
        "type": "Gold", "typeColor": "#ffd700",
        "sponsorships": [
          { "name": "IO Digital", "href": "https://www.iodigital.com/nl", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/io.jpg" },
          { "name": "Smals", "href": "https://www.smals.be/nl", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/smalict.jpg" },
          { "name": "DXC", "href": "https://dxc.com/us/en", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/dxctechnology.jpg" },
          { "name": "Red Hat", "href": "https://www.redhat.com/en", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/RedHat.jpg" },
          { "name": "Sonarsource", "href": "https://www.sonarsource.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/05/sonar.jpg" },
          { "name": "Splunk", "href": "http://www.splunk.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/06/splunk-2023.jpg" },
          { "name": "VMWare Tanzu", "href": "https://tanzu.vmware.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/07/VMWare.jpg" },
          { "name": "Gitlab", "href": "https://gitlab.com/", "logoUrl": "https://devoxx.be/wp-content/uploads/2023/08/GitLab.jpg" }
        ]
      }, ....
    ]
    ....
  }
```

List of Sponsors for your events, grouped by levels.  

<img width="300" alt="Cursor_and_Firebase_Emulator_Suite" src="https://github.com/voxxrin/voxxrin3/assets/603815/47f2fb69-895c-4fa6-9636-fc938142c619">


## Event Features configuration

All these properties are intended to provide feature flags for your event.

### /features/favoritesEnabled [*]

```
  "features": {
    ...
    "favoritesEnabled": true,
    ...
  }
```

Allows to enable favorites button (and stats) on your event talks.  
Note that by enable this feature, you also enable "Favorites" Event's tab.  
Not sure if this really makes sense to NOT enable this feature.

<img width="300" alt="Favorites_feature_flag" src="https://github.com/voxxrin/voxxrin3/assets/603815/07151f9b-502e-419b-8793-1f242fa3e895">

<img width="300" alt="Favorites_on_talk_details" src="https://github.com/voxxrin/voxxrin3/assets/603815/24ab7659-9874-45b2-8369-80e12608035a">


### /features/roomsDisplayed [*]

```
  "features": {
    ...
    "roomsDisplayed": true,
    ...
  }
```

Show (or hide) room on Schedule.  
A lot of conferences organize their timeslots without allocating talks to rooms because they need attendees (favourites) votes to allocate most favorited talks on largest rooms.  

This feature flag allows to configure this.  

<img width="300" alt="Room_hidden_on_schedule_screen" src="https://github.com/voxxrin/voxxrin3/assets/603815/2eaf9449-2bcb-49fe-8d9d-2707b92a8f10">
<img width="300" alt="Rooms_on_talk_details" src="https://github.com/voxxrin/voxxrin3/assets/603815/9d6487d4-5411-4f22-8736-c94f4df01882">
<img width="300" alt="Room_hidden_on_favorites_screen" src="https://github.com/voxxrin/voxxrin3/assets/603815/d5857287-c2df-4e9a-8c2a-c73729dfa551">


<img width="300" alt="Room_displayed_on_schedule" src="https://github.com/voxxrin/voxxrin3/assets/603815/7e9dd025-4a2c-4232-a0bb-65ac03ccc3bf">
<img width="300" alt="Rooms_displayed_on_talk_details" src="https://github.com/voxxrin/voxxrin3/assets/603815/04ed84c2-68db-403d-9ac0-e4ab9015a1a8">
<img width="300" alt="Rooms_displayed_on_favorites_screen" src="https://github.com/voxxrin/voxxrin3/assets/603815/41c52d89-6fb1-4793-99ee-5eb4d355f06d">



### /features/remindMeOnceVideosAreAvailableEnabled [*]

```
  "features": {
    ...
    "remindMeOnceVideosAreAvailableEnabled": true,
    ...
  }
```

Enable (or disable) "watch later" feature.  
This feature allows attendees to mark talks as "to be watched later", for instance when they favourited multiple talk on the same timeslot.  

Enabling this feature will have multiple impacts:  
- A "watch button" will be displayed on schedule page.  
  In case Feedbacks are enabled (through [/features/ratings/*](#featuresratingsscale-) flags), there will no longer be any "quick feedback" button on Schedule Page ("watch later" and "quick feedback" are mutually exclusive on schedule talks).  
  This is done on purpose, because we want to avoid "quick feedbacks" direct link given that we want to ask for "watch later" talks when clicking on timeslot-level feedback button.
- When clicking on timeslot-level feedback button, a new step will be introduced prior to rating talk.  
  This step will allow to mark **other favourited talks** as "to watch later".  


<img width="300" alt="Watch_later_disabled_on_schedule" src="https://github.com/voxxrin/voxxrin3/assets/603815/eccd8612-46ee-48eb-b171-0df104fc963b">

<img width="300" alt="Watch_later_enabled_on_schedule_page" src="https://github.com/voxxrin/voxxrin3/assets/603815/925f309d-7219-4fa8-963b-2abb499d6222">

_**TODO**: Add watch later personal screens once implemented_

### /features/showInfosTab

```
  "features": {
    ...
    "showInfosTab": true,
    ...
  }
```

Allows to show "Infos" tab on Selected Event screen.  
This screen shows various information about the event (venue infos, sponsors, social medias etc.)  


<img width="300" alt="Infos_tab" src="https://github.com/voxxrin/voxxrin3/assets/603815/2575c0a3-5dca-4e2b-b6ba-cca1f4a7b41b">


### /features/showRoomCapacityIndicator

```
  "features": {
    ...
    "showRoomCapacityIndicator": true,
    ...
  }
```

Allows to show Room Capacity indicator on top of incoming talks.  

⚠️ Please, don't enable this feature if you're not able to call API endpoint to update room capacity in realtime (for instance, thanks to helpers in the rooms) all over the conference days, as the indicator is taking some space in the UI and could be seen as useless if no real feedback is provided.  

<img width="300" alt="Room_Capacity_indicator" src="https://github.com/voxxrin/voxxrin3/assets/603815/ddd391b9-1593-4688-8eab-b7690240e37f">

<img width="300" alt="Cursor_and_Voxxrin" src="https://github.com/voxxrin/voxxrin3/assets/603815/5eb2a7a3-794f-47f8-9213-439ccb33ce6c">

This info is only displayed **on the next talk** (depending on the running time) for each room where the info has been brought up.  

It is displayed until **a time cut-off of 85% of the talk duration**.  

If I take the above example of keynotes lasting from 9h to 9h25, then at 9h21 (85%) the indicator will disappear from keynote talks. Any Room Capacity indication raised by event room managers **after 9h21** will then **concern room's next talk**.  

As long as no information is received from event room managers (after 9.21am), **no indicator is displayed** for the talk concerned.  

Some **Endpoint APIs** allow conference organizers to call Voxxrin in order to **share room capacity indications**, which is then reflected in realtime on the mobile app.


### /features/hideLanguages [*]

```
  "features": {
    ...
    "hideLanguages": [ "FR" ],
    ...
  }
```

This field contains a list of [/supportedTalkLanguages](#supportedtalklanguages-)' `id` field.  

This allows to hide some of the languages in the UI: this is particularly useful when you have 2 languages during your event, and you consider one of them as the "(implicitely) default language" (you should hide it in the UI)  

Note that when you have a **single [/supportedTalkLanguages](#supportedtalklanguages-) entry**, language **will be hidden by default** (no need to configure this /features/hideLanguages field)


<img width="300" alt="Showing_EN_lang_on_event" src="https://github.com/voxxrin/voxxrin3/assets/603815/ff4f1cfb-cd18-49de-b247-5c1930371314">

### /features/topRatedTalks

```
  "features": {
    ...
    "topRatedTalks": {
      "minimumNumberOfRatingsToBeConsidered": 10,
      "minimumAverageScoreToBeConsidered": 3,
      "numberOfDailyTopTalksConsidered": 10
    },
    ...
  },
```

This flag allows to define how top rated talks will be considered on your event:  
- Talk with less than `features/minimumNumberOfRatingsToBeConsidered` ratings will be ignored in top rated talks listing
- Talk with average score lower than `features/minimumAverageScoreToBeConsidered` will be ignored in top rated talks listing
- Only `features/numberOfDailyTopTalksConsidered` daily talks will be considered


## /features/ratings/* [*]

This section allows to configure Feedbacks ratings in Voxxrin.  

Feedbacks will be **enabled** if and only if **at least one `ratings` child node** has its **`enabled` flag** set to **true**.  

Enabling feedbacks implies following changes in the UI:  
- Adds a per-timeslot button on Schedule tab, only on **PAST** timeslots
- Adds a Floating Action Button on Schedule tab, allowing to chose a **PAST** timeslot to rate
- Adds a quick feedback per-talk button on Schedule tab, only if [/features/remindMeOnceVideosAreAvailableEnabled](#featuresremindMeOnceVideosAreAvailableEnabled-) flag is `false`
- Adds a `Feedbacks` tab on your Event's page

A showcase of the Feedback feature can be seen on the [Showcase page](https://github.com/voxxrin/voxxrin3/wiki/Voxxrin-3-features-showcase#you-can-rate-talks) in the wiki.  


### /features/ratings/scale [*]

```
  "features": {
    ...
    "ratings": {
      "scale": {
        "enabled": true,
        "icon": "star",
        "labels": [
          "There are rooms for improvement",
          "Talk was OK",
          "Good talk",
          "Great talk",
          "Amazing talk"
        ]
      },
      ...
    },
    ...
```

This feature allows to configure **linear rating** on your event, allowing to rate a talk from 1 to X (X being deduced from a number of choices).  

<img width="300" alt="No_linear_scale_entered_yet" src="https://github.com/voxxrin/voxxrin3/assets/603815/b529818d-5f3c-4ab1-8d3d-540c219c33e6">

<img width="300" alt="Linear_scale_entered" src="https://github.com/voxxrin/voxxrin3/assets/603815/64241c8f-5bee-4766-a281-09c512a50263">


### /features/ratings/bingo [*]

```
  "features": {
    ...
    "ratings": {
      ...
      "bingo": {
        "enabled": true,
        "isPublic": false,
        "choices": [
          { "id": "1", "label": "Difficult to understand" },
          { "id": "2", "label": "Too fast" },
          { "id": "3", "label": "Not enough demos/samples" },
          { "id": "4", "label": "Complicated" },
          { "id": "5", "label": "Too slow" },
          { "id": "33", "label": "Learned something new" },
          { "id": "56", "label": "This was fun!" },
          { "id": "68", "label": "Very interesting" },
          { "id": "85", "label": "Awesome content" },
          { "id": "90", "label": "Really enjoyed this" },
          { "id": "95", "label": "Amazing speaker" },
          { "id": "100", "label": "A new Devoxx Rock Star is born" },
          { "id": "105", "label": "Venkat in the making" }
        ]
      },
      ...
    },
    ...
```

This feature allows to configure **bingo rating** on your event.  
Bingo shows a listing of pre-defined choices used to qualify the talk (multiple choices can be selected by attendees).  

`isPublic` flag tells if bingo feedbacks will be public or not (by default, it won't). Public bingo means that other attendees' ratings are visible, while Private bingo means only speaker will see attendees' ratings.  

_Currently, public bingo are not implemented (yet).  _

<img width="300" alt="bingo_multi_choices" src="https://github.com/voxxrin/voxxrin3/assets/603815/0f2bb39e-29c8-48a0-9cd4-ecda5d0b5ea2">


### /features/ratings/free-text

```
  "features": {
    ...
    "ratings": {
      ...
      "free-text": {
        "enabled": false,
        "maxLength": 400
      },
      ...
    },
    ...
```

Allows to enable free-text comments for a talk.  

For moderation issues, only **authenticated users** will be able to submit such free text comments.  

Those Free text comments should be automatically moderated based on LLM moderation (see this [OpenAI dedicated endpoint](https://platform.openai.com/docs/guides/moderation)).  

At the moment, this feature **is not implemented** (yet).  


_TODO: Add screenshot once feature will be implemented_


### /features/ratings/custom-scale

```
  "features": {
    ...
    "ratings": {
      ...
      "custom-scale": {
        "enabled": false,
        "choices": [
          { "id": "happy", "icon": "happy" },
          { "id": "sad", "icon": "sad" }
        ]
      },
      ...
    },
    ...
```

Allows to configure custom rating scale, which is icon-based.  
This kind of rating is less interesting than regular `scale` (linear scaling) as we won't be able to calculate average scores based on it.  

<img width="300" alt="custom_scale_example" src="https://github.com/voxxrin/voxxrin3/assets/603815/e8428ac6-b2cd-4752-b486-5e89538c6c00">


### /features/recording

```
  "features": {
    ...
    "recording" {
      "platform": "youtube",
      "youtubeHandle": "DevoxxForever",
      "ignoreVideosPublishedAfter": "2023-10-10",
      // "recordedFormatIds": [....],
      "notRecordedFormatIds": ["954", "968", "984"]
      // "recordedRoomIds": [....],
      // "notRecordedRoomIds": [....],
      "excludeTitleWordsFromMatching": ["Devoxx", "Belgium", "2023"]
    }
    ...
  },
```

These nodes are used to configure recording crawler, aiming at linking each talk to its recording (when one has been made) on a video platform such as Youtube.  

<img width="300" alt="Recording_on_talk_details" src="https://github.com/voxxrin/voxxrin3/assets/603815/23ffb629-ddf5-43e1-9bac-9d24908831cd">


The crawler is going to look at video titles in a recording platform, and will try to guess which talk is best matching the recording, based on the talk's context (talk title, speaker names, format duration, etc.).  

**platform (*)**: Currently, only `youtube` is supported, but we might think about implementing some other crawlers in the future.  
**youtubeHandle (*)**: Should be set only if `platform=youtube`. This corresponds to the Youtube handle hosting every records from your event.  
**ignoreVideosPublishedAfter**: For crawling performance reasons, you can set a maximum date after which every published videos will be ignored. Please, note that any video published _before_ first day of the event will de facto be ignored (for same performance reasons).  
**recordedFormatIds / notRecordedFormatIds**: List of format ids from which the crawler will / will not try to find any recordings in the target platform.
**recordedRoomIds / notRecordedRoomIds**: Same than `recordedFormatIds / notRecordedFormatIds`, but with room ids.  
**excludeTitleWordsFromMatching**: List of words that will be removed from Youtube video title and/or talk title when trying to match talk and video titles. The crawler is based on [`string-similarity-js`](https://github.com/stephenjjbrown/string-similarity-js) library for the matching strategy. It means that if, for instance, we append something like `Voxxed Days Thessaloniki 2023` on every youtube videos, and given that these words will not be present in talk titles, it will make useless noise in the title matching score. That's why we want to remove such repeating words if there are some on your videos.  


## Various Formatting options

This section allows to customize some formattings used for your event.

### /formattings/talkFormatTitle

```
  ...
  "formattings": {
    ...
    "talkFormatTitle": "with-duration",
    ...
  },
  ...
```

Tells if talk format should have its duration appended in its title (or not).  
Valid values: `with-duration` (default), `without-duration`.  
This can be useful if, for some reasons, API providing talk formats already includes the format duration in its title (it's the case, for instance, in openplanner crawler).

This will impact talk formats breakdown in various places in the app :  

<img width="300" alt="Talk_format_without_duration" src="https://github.com/user-attachments/assets/8ecf5dc4-65c8-43cc-9571-3b72902bcc94">
<img width="300" alt="talk_format_with_duration" src="https://github.com/user-attachments/assets/fb008648-c7f0-4375-a921-172505a7ed2a">

### /formattings/parseMarkdownOn

```
  ...
  "formattings": {
    ...
    "parseMarkdownOn": ["speaker-bio", "talk-summary"],
    ...
  },
  ...
```

Tells Voxxrin parser that a Markdown -> HTML extra step will need to be performed during crawling of your event, so that some data are nicely displayed on the mobile app.  
Valid values: `speaker-bio`, `talk-summary` (by default, **none of them are enabled**).  

<img width="300" alt="without_markdown" src="https://github.com/user-attachments/assets/93111d7b-0fea-47e1-ad0b-92a608cadf67">
<img width="300" alt="markdown_activated" src="https://github.com/user-attachments/assets/c19f9c65-0b0a-459d-b2e5-e8a4d6cecdcc">


## Event global theme customization

This section allows to customize the graphical ambience of your event.  

### /logoUrl [*]

```
  ...
  "logoUrl": "https://devoxx.be/wp-content/uploads/2019/05/DEVOXX-Name-Only-TransparentBackground.png",
  ...
```

Logo representing your event.  
Please, if you use some kind of transparency, use a logo having a good contrast with [/theming/colors/primaryHex and /theming/colors/primaryContrastHex](#themingcolors-).  

<img width="300" alt="Logo_on_event_list" src="https://github.com/voxxrin/voxxrin3/assets/603815/05983a46-5732-4d61-b172-b86482315b0c">

<img width="300" alt="Logo_on_infos_page" src="https://github.com/voxxrin/voxxrin3/assets/603815/7d7bedc8-4cff-47d8-9a5c-d87f714a945e">

<img width="300" alt="Logo_on_talk_feedbacks_page" src="https://github.com/voxxrin/voxxrin3/assets/603815/4222e209-e980-4458-b194-e0de8dfd8088">

### /headingBackground

```
  "headingBackground": "transparent",
```

CSS Background used in Event's header.  
Should match CSS' [`background` property specification](https://developer.mozilla.org/en-US/docs/Web/CSS/background).  

Defaulted to `linear-gradient(0deg, rgba(var(--voxxrin-event-theme-colors-primary-rgb), 0.4802) 0%, rgba(var(--voxxrin-event-theme-colors-primary-rgb), 0.98) 52.84%)`  
_where `--voxxrin-event-theme-colors-primary-rgb` corresponds to `theming.primaryHex` color._  

<img width="300" alt="Event_heading_background" src="https://github.com/user-attachments/assets/ce813de6-04e7-4089-83f1-642292e01d39">


### /backgroundUrl [*] and /theming/headingSrcSet

```
  ...
  "backgroundUrl": "https://www.devoxx.fr/wp-content/uploads/2025/03/devoxx_fr_25_voxxrin_500.png",
  "theming": {
   ...
    "headingSrcSet": [
      {"url": "https://www.devoxx.fr/wp-content/uploads/2025/03/devoxx_fr_25_voxxrin_500.png", "descriptor": "500w" },
      {"url": "https://www.devoxx.fr/wp-content/uploads/2025/03/devoxx_fr_25_voxxrin_1000.png", "descriptor": "1000w" },
      {"url": "https://www.devoxx.fr/wp-content/uploads/2025/03/devoxx_fr_25_voxxrin_2000.png", "descriptor": "2000w" }
    ]
   ...
   },
  ...
```

Background used to capture the atmosphere of your event.  

`/theming/headingSrcSet` is not considered mandatory (if not set, `backgroundUrl` will be used instead) and is used to provide **width/resolution-based pictures** in the header of your event (this is going to fill [srcset](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/srcset) heading picture attribute)

This background is used at different places in the app.  

<img width="300" alt="Background_on_pinned_event" src="https://github.com/voxxrin/voxxrin3/assets/603815/1282206f-7eed-4c63-969c-5d159a5b449e">

<img width="300" alt="Background_on_event_header" src="https://github.com/voxxrin/voxxrin3/assets/603815/28c40b1a-986f-41a7-907d-a1f07f7bee36">

<img width="300" alt="Background_url_on_My_talks_with_feedbacks" src="https://github.com/voxxrin/voxxrin3/assets/603815/ea4a7569-0fec-4a81-8d47-4d66314e2e7f">

**Note**: even if you provide `/theming/headingSrcSet` entry, `backgroundUrl` remains used on the events listing page.


### /theming/colors [*]

```
  ...
  "theming": {
    "colors": {
      "primaryHex": "#F78125",
      "primaryContrastHex": "#FFFFFF",
      "secondaryHex": "#3880FF",
      "secondaryContrastHex": "#FFFFFF",
      "tertiaryHex": "#202020",
      "tertiaryContrastHex": "#FFFFFF"
    }
  },
  ...
```

This theming colors allows to configure the global atmosphere of your event in Voxxrin.  

Please, try to pick 3 different colors for the primary / secondary / tertiary, and avoid picking white colors here also.  


Primary color will be used at various different places, including most of the icons:  

<img width="300" alt="Primary_on_schedule_page" src="https://github.com/voxxrin/voxxrin3/assets/603815/1f91e5bc-33b9-4a43-a0cb-c538061a4378">


Secondary color will be used as some place, mainly used on Feedbacks:

<img width="300" alt="Secondary_color_on_schedule_page" src="https://github.com/voxxrin/voxxrin3/assets/603815/6b0dee79-0489-4ba0-b87c-ca5bc8b8fc62">


Tertiary color will be used more rarely:

<img width="300" alt="Tertiary_color_on_schedule_page" src="https://github.com/voxxrin/voxxrin3/assets/603815/7c0ca066-08c7-42ea-9973-0c85c577b60c">

<img width="300" alt="Tertiary_on_feedback_page" src="https://github.com/voxxrin/voxxrin3/assets/603815/23e3cb6d-3074-4bf8-b91a-2f41ee161e05">

**Important note**: your colors will have to be applicable in **both** `light` and `dark` css colors schemes. If your theme cannot fit in both color schemes, you will be able to provide variants by using `light` and `dark` intermediate nodes for your colors, for example :
```
  ...
  "theming": {
    "colors": {
      "light": {
        "primaryHex": "#78E23A",
        "primaryContrastHex": "#555555",
        "secondaryHex": "#FFFFFF",
        "secondaryContrastHex": "#FF7327",
        "tertiaryHex": "#FFFFFF",
        "tertiaryContrastHex": "#8FAADC"
      },
      "dark": {
        "primaryHex": "#555555", // Primary hex and contrast hex are swapped in dark mode
        "primaryContrastHex": "#78E23A",
        "secondaryHex": "#FFFFFF",
        "secondaryContrastHex": "#FF7327",
        "tertiaryHex": "#FFFFFF",
        "tertiaryContrastHex": "#8FAADC"
      }
    }
  },
  ...
```

This allows following variants in case your theme is "dark by default":
<img width="800" alt="Devoxx_FR_2025_light_theme" src="https://github.com/user-attachments/assets/ccd250c0-f0f8-4a6a-bbb5-e21040daab13" />
<img width="800" alt="Devoxx_FR_2025_dark_theme" src="https://github.com/user-attachments/assets/5d9c81f2-588f-4234-bae0-bd6bfbd5ac2e" />

### /theming/headingCustomStyles

```
  ...
  "theming": {
    "headingCustomStyles": {
      "title": "color: white; font-family: Poppins, sans-serif;",
      "subTitle": "color: white; font-family: Poppins, sans-serif;",
      "banner": ""
    }
  },
  ...
```

Allows to provide custom (inlined) styles for various DOM elements in the header :
- `title`: use this style to customize header title
- `subTitle`: use this style to customize header sub-title
- `banner`: use this style to customize header banner image

### /theming/customImportedFonts

```
  ...
  "theming": {
    "customImportedFonts": [{
      "provider": "google-fonts",
      "family": "Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900"
    }]
  },
  ...
```

Allows to provide an array of additional imported font urls within your event space.  
These fonts will then be usable through `/theming/headingCustomStyles` (`Poppins` font can then be referenced in example from previous section).  

**Important note**: following urls will be imported based on `provider` values below:

| provider | url |
|----|-----|
| `google-fonts` | `https://fonts.googleapis.com/css2?family=${family}&display=swap` |


## Event Schedule master data & theming

This section allows to configure Schedule master data & theming.

### /supportedTalkLanguages [*]

```
  ...
  "supportedTalkLanguages": [
    { "id": "en", "themeColor": "#165CE3", "label": "EN" }
  ],
  ...
```

List of supported talk language on the event, and potential color attached to these languages.  

<img width="300" alt="Language_color_used" src="https://github.com/voxxrin/voxxrin3/assets/603815/3c5b783c-d9f2-44cb-8acb-5b35080dbc4e">

### /rooms [*]

```
  ...
  "rooms": [
    { "id": "1160", "title": "Room 4" },
    { "id": "1159", "title": "Room 5" },
    { "id": "1158", "title": "Room 6" },
    { "id": "1156", "title": "Room 8" },
    { "id": "1155", "title": "Room 9" },
    { "id": "1157", "title": "Room 7" },
    { "id": "1151", "title": "BOF 1"  },
    { "id": "1152", "title": "BOF 2"  },
    { "id": "1161", "title": "Room 3" },
    { "id": "1154", "title": "Room 10"}
  ],
  ...
```

List of rooms alongside their (displayed) label.  
Note that no color is assigned to rooms as we don't need it.

<img width="300" alt="Rooms" src="https://github.com/voxxrin/voxxrin3/assets/603815/60a26d35-0b20-4870-a4e1-661e7812b8f0">

### /talkTracks [*]

```
  ...
  "talkTracks": [
    { "id": "1251", "themeColor": "#AFA003", "title": "Architecture" },
    { "id": "1252", "themeColor": "#1246B0", "title": "Data & AI" },
    { "id": "1254", "themeColor": "#BF5C57", "title": "Build & Deploy" },
    { "id": "1701", "themeColor": "#7B4A4A", "title": "Development Practices" },
    { "id": "2754", "themeColor": "#C30000", "title": "Java" },
    { "id": "2758", "themeColor": "#4D9E5E", "title": "Mind the Geek" },
    { "id": "2760", "themeColor": "#B076BA", "title": "UI & UX" },
    { "id": "1256", "themeColor": "#6441CA", "title": "Server Side Java" },
    { "id": "1255", "themeColor": "#147D73", "title": "Security" },
    { "id": "1253", "themeColor": "#9F0E3A", "title": "People & Culture" }
  ],
  ...
```

List of supported talk tracks on the event, and colors attached to these tracks.  
Please try to use dedicated colors for each track.  

<img width="300" alt="Talk_tracks" src="https://github.com/voxxrin/voxxrin3/assets/603815/9836c01c-194b-4260-b029-0ab4b28e7776">

### /talkFormats [*]

```
  ...
  "talkFormats": [
    { "id": "951", "title": "Conference", "duration": "PT50m", "themeColor": "#165CE3" },
    { "id": "959", "title": "Deep Dive", "duration": "PT180m", "themeColor": "#165CE3" },
    { "id": "968", "title": "Hands-on Lab", "duration": "PT180m", "themeColor": "#EA7872" },
    { "id": "957", "title": "Tools-in-Action", "duration": "PT30m", "themeColor": "#935A59" },
    { "id": "984", "title": "Hands-on Lab", "duration": "PT120m", "themeColor": "#3EDDEF" },
    { "id": "954", "title": "BOF", "duration": "PT60m", "themeColor": "#69BE72" },
    { "id": "68051", "title": "Keynote", "duration": "PT45m", "themeColor": "#165CE3" },
    { "id": "955", "title": "Keynote", "duration": "PT20m", "themeColor": "#EA7872" },
    { "id": "1005", "title": "Lunch talk", "duration": "PT45m", "themeColor": "#3EDDEF" },
    { "id": "956", "title": "Closing keynote", "duration": "PT45m", "themeColor": "#3EDDEF" }
  ]
  ...
```

List of supported talk formats on the event, and potential color attached to these formats.  

If you have similar formats (like, `Keynote` with different durations in example above), please use similar colors for these.  

<img width="300" alt="Talk_formats" src="https://github.com/voxxrin/voxxrin3/assets/603815/b49b0949-de0e-425b-b304-cce40146ae97">
