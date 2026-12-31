# Buffer kontrolü

```
Kanal bağlı: sermenkreatif (679b445ca31978b79c5e06e4)
Instagram türleri: {'post': 'post', 'reel': 'reel', 'story': 'story'}
metadata.instagram alanları: audio: InstagramAudioSelectionInput, collaborators: String, firstComment: String, geolocation: InstagramGeolocationInput, isAiGenerated: Boolean, link: String, shouldShareToFeed: Boolean (ZORUNLU), stickerFields: InstagramStickerFieldsInput, trialReelGraduationStrategy: InstagramTrialReelGraduationStrategy, type: PostType (ZORUNLU)
Hikaye bağlantı alanı: link
```

## 2026-12-31 gönderilerinin durumu

```
Sorulacak kayit: 2
  2026-12-31T09:00  6b35b565897ea29066d3253c  2026-11-28-creality-filament|gonderi
  2026-12-31T13:00  6b35b5655871fb99d59dece2  urun/yesil-koala-anahtarlik-orgu-gorunumlu-3d-baski-canta-susu|gonderi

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
  2026-11-28-creality-filament|gonderi
    {"id": "6b35b565897ea29066d3253c", "status": "sent", "dueAt": "2026-12-31T06:00:00.000Z", "sentAt": "2026-12-31T06:00:52.301Z", "notificationStatus": null, "schedulingType": "automatic", "sharedNow": false, "shareMode": "customScheduled", "channelId": "679b445ca31978b79c5e06e4", "error": null, "assets": [{"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/9d12c7beca0fe4e0b9461d0ebae16c964604d0d9/2026-11-28-creality-filament/1.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/9d12c7beca0fe4e0b9461d0ebae16c964604d0d9/2026-11-28-creality-filament/1.jpg", "type": "image"}]}
  urun/yesil-koala-anahtarlik-orgu-gorunumlu-3d-baski-canta-susu|gonderi
    {"id": "6b35b5655871fb99d59dece2", "status": "sent", "dueAt": "2026-12-31T10:00:00.000Z", "sentAt": "2026-12-31T10:04:59.097Z", "notificationStatus": null, "schedulingType": "automatic", "sharedNow": false, "shareMode": "customScheduled", "channelId": "679b445ca31978b79c5e06e4", "error": null, "assets": [{"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/9d12c7beca0fe4e0b9461d0ebae16c964604d0d9/gorsel/urun/yesil-koala-anahtarlik-orgu-gorunumlu-3d-baski-canta-susu-1.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/9d12c7beca0fe4e0b9461d0ebae16c964604d0d9/gorsel/urun/yesil-koala-anahtarlik-orgu-gorunumlu-3d-baski-canta-susu-1.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/9d12c7beca0fe4e0b9461d0ebae16c964604d0d9/gorsel/urun/yesil-koala-anahtarlik-orgu-gorunumlu-3d-baski-canta-susu-2.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/9d12c7beca0fe4e0b9461d0ebae16c964604d0d9/gorsel/urun/yesil-koala-anahtarlik-orgu-gorunumlu-3d-baski-canta-susu-2.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/9d12c7beca0fe4e0b9461d0ebae16c964604d0d9/gorsel/urun/yesil-koala-anahtarlik-orgu-gorunumlu-3d-baski-canta-susu-3.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/9d12c7beca0fe4e0b9461d0ebae16c964604d0d9/gorsel/urun/yesil-koala-anahtarlik-orgu-gorunumlu-3d-baski-canta-susu-3.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/9d12c7beca0fe4e0b9461d0ebae16c964604d0d9/gorsel/urun/yesil-koala-anahtarlik-orgu-gorunumlu-3d-baski-canta-susu-4.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/9d12c7beca0fe4e0b9461d0ebae16c964604d0d9/gorsel/urun/yesil-koala-anahtarlik-orgu-gorunumlu-3d-baski-canta-susu-4.jpg", "type": "image"}, {"id": null, "mimeType": "image/jpeg", "source": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/9d12c7beca0fe4e0b9461d0ebae16c964604d0d9/gorsel/urun/yesil-koala-anahtarlik-orgu-gorunumlu-3d-baski-canta-susu-5.jpg", "thumbnail": "https://raw.githubusercontent.com/sedatisc/instagram-gorseller/9d12c7beca0fe4e0b9461d0ebae16c964604d0d9/gorsel/urun/yesil-koala-anahtarlik-orgu-gorunumlu-3d-baski-canta-susu-5.jpg", "type": "image"}]}
```
