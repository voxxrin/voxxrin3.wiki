The Event Descriptor is used to globally configure your event in Voxxrin.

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
  "timezone": "Europe/Brussels",
  "peopleDescription": null,
  "websiteUrl": "https://devoxx.be",
  "start": "2023-10-02",
  "end": "2023-10-06",
  "days": [
    { "id": "monday", "localDate": "2023-10-02" },
    { "id": "tuesday", "localDate": "2023-10-03" },
    { "id": "wednesday", "localDate": "2023-10-04" },
    { "id": "thursday", "localDate": "2023-10-05" },
    { "id": "friday", "localDate": "2023-10-06" }
  ],
  "description": null,
  "infos": {
    "eventDescription": "Kinepolis Antwerp",
    "venuePicture": "https://devoxx.be/wp-content/uploads/2023/08/kinepolis.jpeg"
  },
  "location": {
    "country": "Belgium",
    "city": "Antwerp"
  },
  "logoUrl": "https://devoxx.be/wp-content/uploads/2019/05/DEVOXX-Name-Only-TransparentBackground.png",
  "backgroundUrl": "https://devoxx.be/wp-content/uploads/2023/06/time-min.jpg",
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
  "keywords": [ "Devoxx", "Java", "AI", "Cloud", "Big data", "Web", "Spring Boot", "Microservices", "Kubernetes", "Docker", "Serverless", "Architecture", "Security", "Performance", "Reactive", "Functional" ],
  "features": {
    "hideLanguages": [],
    "favoritesEnabled": true,
    "roomsDisplayed": true,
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
    "remindMeOnceVideosAreAvailableEnabled": false
  },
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
  "supportedTalkLanguages": [
    { "id": "en", "themeColor": "#165CE3", "label": "EN" }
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

## Event Family

### /eventFamily

## Editorial description of the Event

### /title
### /headingTitle
### /description
### /timezone
### /peopleDescription
### /websiteUrl
### /location
### /keywords
### /start & /end
### /days

## Information about the event for attendees

### /infos/eventDescription
### /infos/venuePicture
### /infos/address
### /infos/floorPlans
### /socialMedias
### /sponsors


### TODO: To be added

## Event Features configuration

### /features/favoritesEnabled
### /features/roomsDisplayed
### /features/remindMeOnceVideosAreAvailableEnabled
### /features/showInfosTab
### /features/hideLanguages
### /features/ratings/scale
### /features/ratings/bingo
### /features/ratings/free-text
### /features/ratings/custom-scale
### /features/topRatedTalks

## Event global theme customization

### /logoUrl
### /backgroundUrl
### /theming/colors

## Event Schedule configuration & theming

### /supportedTalkLanguages
### /rooms
### /talkTracks
### /talkFormats
