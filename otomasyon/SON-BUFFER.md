# Buffer kontrolü

```
Kanal bağlı: sermenkreatif (679b445ca31978b79c5e06e4)
Instagram türleri: {'post': 'post', 'reel': 'reel', 'story': 'story'}
metadata.instagram alanları: audio: InstagramAudioSelectionInput, collaborators: String, firstComment: String, geolocation: InstagramGeolocationInput, isAiGenerated: Boolean, link: String, shouldShareToFeed: Boolean (ZORUNLU), stickerFields: InstagramStickerFieldsInput, trialReelGraduationStrategy: InstagramTrialReelGraduationStrategy, type: PostType (ZORUNLU)
Hikaye bağlantı alanı: link
```

## 2026-12-16 gönderilerinin durumu

```
Sorulacak kayit: 6
  2026-12-16T09:10  6b21d01047f497f32760f564  2026-11-28-bambu-lab-p3c|gonderi
  2026-12-16T09:50  6b21d011cb7ccd93779fa0d8  2026-11-28-bambu-lab-p3c|hikaye
  2026-12-16T12:10  6b21d01147f497f32760f567  urun/japandi-ayakli-havlu-pecetelik-kulplu|gonderi
  2026-12-16T12:50  6b21d0127c4af8f7e6aeb427  urun/japandi-ayakli-havlu-pecetelik-kulplu|hikaye
  2026-12-16T17:24  6b21d012cb7ccd93779fa355  urun/bitki-sulama-kuresi-yavas-sulama-aparati|gonderi
  2026-12-16T18:04  6b21d01296e59724dcbc28fe  urun/bitki-sulama-kuresi-yavas-sulama-aparati|hikaye

--- Query alanlari ---
  account()
  assets(input)
  dailyPostingLimits(input)
  channel(input)
  channels(input)
  aggregatedPostMetrics(input)
  snippets(after, first, input)
  collaborationNotes(after, first, input)
  post(input)
  posts(after, first, input)
  contentItem(input)
  contentItems(after, first, input)
  tag(input)
  tagsV2(after, first, input)
  selectableTeamMembers(after, first, input)
  instagramAudio(input)
  instagramAudioPreview(input)
  searchInstagramAudio(input)
  trendingInstagramAudio(input)
  instagramAudioCatalog(input)
  searchInstagramAudioCatalog(input)
  engagementById(input)
  engagementConversationById(input)
  engagementConversations(input)
  engagementCountsByChannelIds(input)
  engagementCountsByPostIds(input)
  engagementInboxByChannelIds(after, first, input)
  engagementInboxByPostIds(after, first, input)
  engagementOwnCountsByPostIds(input)
  engagementScoreForChannels(input)
  postsWithEngagements(after, first, input)
  configuration(input)
  postTemplateCatalog(after, first, input)
  postTemplateCatalogEntry(input)
  postTemplateTaxonomy(input)
  postTemplate(input)
  postTemplates(after, first, input)
  ideaGroups(input)
  ideas(after, first, input)

--- Post alanlari ---
  id, allowedActions, assets, author, channel, channelId, channelService, contentItemId, dueAt, error, externalLink, ideaId, isCustomScheduled, metadata, metrics, metricsUpdatedAt, notificationStatus, schedulingType, sentAt, sharedNow, shareMode, status, tags, text, via, createdAt, updatedAt

--- PostInput alanlari ---
  id

--- PostPublishingError alanlari ---
  message, rawError, supportUrl

--- Asset alanlari ---
  id, mimeType, source, status, thumbnail, type

--- Gonderi durumlari ---
  2026-11-28-bambu-lab-p3c|gonderi
    {"id": "6b21d01047f497f32760f564", "status": "sent", "dueAt": "2026-12-16T06:10:00.000Z", "sentAt": "2026-12-16T06:10:10.521Z", "notificationStatus": null, "schedulingType": "automatic", "sharedNow": false, "shareMode": "customScheduled", "channelId": "679b445ca31978b79c5e06e4", "error": null, "assets": [{"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/2026-11-28-bambu-lab-p3c/1.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/2026-11-28-bambu-lab-p3c/1.jpg", "type": "image"}]}
  2026-11-28-bambu-lab-p3c|hikaye
    {"id": "6b21d011cb7ccd93779fa0d8", "status": "sent", "dueAt": "2026-12-16T06:50:00.000Z", "sentAt": "2026-12-16T06:50:11.380Z", "notificationStatus": null, "schedulingType": "automatic", "sharedNow": false, "shareMode": "customScheduled", "channelId": "679b445ca31978b79c5e06e4", "error": null, "assets": [{"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/2026-11-28-bambu-lab-p3c/hikaye.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/2026-11-28-bambu-lab-p3c/hikaye.jpg", "type": "image"}]}
  urun/japandi-ayakli-havlu-pecetelik-kulplu|gonderi
    {"id": "6b21d01147f497f32760f567", "status": "sent", "dueAt": "2026-12-16T09:10:00.000Z", "sentAt": "2026-12-16T09:10:50.956Z", "notificationStatus": null, "schedulingType": "automatic", "sharedNow": false, "shareMode": "customScheduled", "channelId": "679b445ca31978b79c5e06e4", "error": null, "assets": [{"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-1.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-1.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-2.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-2.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-3.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-3.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-4.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-4.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-5.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-5.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-6.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-6.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-7.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-7.jpg", "type": "image"}]}
  urun/japandi-ayakli-havlu-pecetelik-kulplu|hikaye
    {"id": "6b21d0127c4af8f7e6aeb427", "status": "sent", "dueAt": "2026-12-16T09:50:00.000Z", "sentAt": "2026-12-16T09:50:11.021Z", "notificationStatus": null, "schedulingType": "automatic", "sharedNow": false, "shareMode": "customScheduled", "channelId": "679b445ca31978b79c5e06e4", "error": null, "assets": [{"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-1.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/japandi-ayakli-havlu-pecetelik-kulplu-1.jpg", "type": "image"}]}
  urun/bitki-sulama-kuresi-yavas-sulama-aparati|gonderi
    {"id": "6b21d012cb7ccd93779fa355", "status": "sent", "dueAt": "2026-12-16T14:24:00.000Z", "sentAt": "2026-12-16T14:24:43.572Z", "notificationStatus": null, "schedulingType": "automatic", "sharedNow": false, "shareMode": "customScheduled", "channelId": "679b445ca31978b79c5e06e4", "error": null, "assets": [{"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/bitki-sulama-kuresi-yavas-sulama-aparati-1.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/bitki-sulama-kuresi-yavas-sulama-aparati-1.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/bitki-sulama-kuresi-yavas-sulama-aparati-2.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/bitki-sulama-kuresi-yavas-sulama-aparati-2.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/bitki-sulama-kuresi-yavas-sulama-aparati-3.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/bitki-sulama-kuresi-yavas-sulama-aparati-3.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/bitki-sulama-kuresi-yavas-sulama-aparati-4.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/bitki-sulama-kuresi-yavas-sulama-aparati-4.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/bitki-sulama-kuresi-yavas-sulama-aparati-5.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/bitki-sulama-kuresi-yavas-sulama-aparati-5.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/bitki-sulama-kuresi-yavas-sulama-aparati-6.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/bitki-sulama-kuresi-yavas-sulama-aparati-6.jpg", "type": "image"}]}
  urun/bitki-sulama-kuresi-yavas-sulama-aparati|hikaye
    {"id": "6b21d01296e59724dcbc28fe", "status": "sent", "dueAt": "2026-12-16T15:04:00.000Z", "sentAt": "2026-12-16T15:15:22.907Z", "notificationStatus": null, "schedulingType": "automatic", "sharedNow": false, "shareMode": "customScheduled", "channelId": "679b445ca31978b79c5e06e4", "error": null, "assets": [{"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/bitki-sulama-kuresi-yavas-sulama-aparati-1.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/84fe0411d7a7e27c2386ecd95a31e160f366049f/gorsel/urun/bitki-sulama-kuresi-yavas-sulama-aparati-1.jpg", "type": "image"}]}
```
