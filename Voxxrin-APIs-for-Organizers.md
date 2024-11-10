Voxxrin has a number of HTTP APIs used for organizers. 

# Pre-requisites

To call these APIs, you will need to know these important variables:
- `eventId` corresponding to the event you want to get/update informations. This is generally a short name and you can guess it by looking at the URL on your Voxxrin instance:
<img width="300" alt="Event_id_in_url" src="https://github.com/user-attachments/assets/319b2ee7-85d0-418a-9d51-7bf3de4c9a07">

- `baseUrl` for the Voxxrin environment you want to target. For instance, for Demo environment one, it will be https://api-demo.voxxr.in

- `secretToken` allowing you to call the API. This token will look like: `<tokenType>:<event name>:<uuid v4>` where `tokenType` can be valued with `eventOrganizer|familyOrganizer|eventRoomStatsContributor|familyRoomStatsContributor|eventStats|familyStats` (example: `eventOrganizer:my-super-conference:1234567-89ab-cdef-1234567890ab`)

Additionally, and only if your event belongs to a **private space**, you will need to know your space's `spaceToken`, which looks like `<space name>_<uuid v4>` (example: `my-private-space_fedcba9-8765-4321-fedcba987654`)

# API Endpoints

## Trigger an event's refresh schedule request (through your event's crawler)

URIs:
- Any event: `POST {baseUrl}/api/crawlers/{crawlerId}/refreshScheduleRequest?token={secretToken}`

Params:
- [path] `baseUrl`: see Pre-requisites section
- [query] `secretToken`: see Pre-requisites section
- [query] `crawlerId`: should be a crawler code which should be provided by Voxxrin Administrators

Allowed token types:
- `eventOrganizer`: for event organizers
- `familyOrganizer`: for event family organizers

Dummy samples:
```
curl --request POST \
  --url 'https://api-demo.voxxr.in/api/crawlers/myEvt24/refreshScheduleRequest?token=eventOrganizer%3AmyEvt24%3A1234567-89ab-cdef-1234567890ab'
```

<details>
  <summary>Example payload response</summary>

```
{
  "eventId": "myEvt24",
  "days": [
    "Jeudi"
  ],
  "descriptorUrlUsed": "https://path/to/crawler/descriptor.json",
  "durationInSeconds": 1.767000363,
  "messages": []
}
```
</details>

## Get event's talks statistics for every talks

URIs:
- Public events: `GET {baseUrl}/api/events/{eventId}/talksStats?token={secretToken}`
- Private events: `GET {baseUrl}/api/spaces/{spaceToken}/events/{eventId}/talksStats?token={secretToken}`

Params:
- [path] `baseUrl`, `spaceToken`, `eventId`: see Pre-requisites section
- [query] `secretToken`: see Pre-requisites section

Allowed token types:
- `eventOrganizer`: for event organizers
- `familyOrganizer`: for event family organizers
- `eventStats`: for tools requiring event stats (such as conference walls)
- `familyStats`: for family-wide tools requiring event stats (such as conference walls)

Dummy samples:
```
curl --request GET \
  --url 'https://api-demo.voxxr.in/api/events/myEvt24/talksStats?token=eventOrganizer%3AmyEvt24%3A1234567-89ab-cdef-1234567890ab'
```

<details>
  <summary>Example payload response</summary>

```
{
  "perTalkStats": [
    {
      "talkId": "t001",
      "talkTitle": "A super talk title",
      "speakers": [
        "John Doe"
      ],
      "totalFavoritesCount": 42
    },
    ...
  ]
}
```
</details>


## Get event's daily ratings for talks
_To be completed_

GET ${space.pathPrefix}/events/:eventId/dailyRatings/stats
Allowed only for eventOrganizer|familyOrganizer

## Get event's top talks
_To be completed_

GET ${space.pathPrefix}/events/:eventId/topTalks
Allowed only for eventOrganizer|familyOrganizer|eventStats|familyStats

## Get event's talk feedbacks
_To be completed_

GET ${space.pathPrefix}/events/:eventId/talks/:talkId/feedbacks?updatedSince=...
Allowed only for eventOrganizer|familyOrganizer

## Get event's per-talk editor secret URLs
_To be completed_

GET ${space.pathPrefix}/events/:eventId/talksEditors?baseUrl=...
Allowed only for eventOrganizer|familyOrganizer

## Refresh talk recording assets (from Youtube)
_To be completed_

POST ${space.pathPrefix}/events/:eventId/refreshRecordingAssetsRequest?dryRun=true
Allowed only for eventOrganizer|familyOrganizer

## Update multiple rooms statistics (like: capacity)
_To be completed_

POST ${space.pathPrefix}/events/:eventId/rooms/stats
Allowed only for eventOrganizer|familyOrganizer|eventRoomStatsContributor|familyRoomStatsContributor

## Update single room statistics (like: capacity)
_To be completed_

POST ${space.pathPrefix}/events/:eventId/rooms/:roomId/stats
Allowed only for eventOrganizer|familyOrganizer|eventRoomStatsContributor|familyRoomStatsContributor