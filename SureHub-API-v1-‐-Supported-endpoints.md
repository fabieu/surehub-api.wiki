# Endpoint Support Status

- ✅ **Fully supported** – This endpoint is fully implemented.
- ⚠️ **Partially supported** – This endpoint has partial support; some features or parameters may be missing or not fully implemented.
- 🚧 **Not implemented** – This endpoint is not yet implemented.
- ❌ **Not planned** - This endpoint will not be included.

# Endpoints

## AnimoPet

- 🚧`GET /api/animo/pet`

## Authentication

- ✅`POST /api/auth/login`
- ❌`POST /api/auth/register`
- ❌`POST /api/auth/change-password`
- ❌`POST /api/auth/logout`
- ❌`POST /api/auth/reset-password/request`
- ❌`POST /api/auth/reset-password`

## Breed

- 🚧`GET /api/breed/{breedId}`
- 🚧`GET /api/breed`

## Condition

- 🚧`GET /api/condition/{conditionId}`
- 🚧`GET /api/condition`

## Country

- 🚧`GET /api/country/{countryId}`
- 🚧`GET /api/country`

## Device

- ✅`GET /api/device`
- ✅`GET /api/device/{deviceId}`
- ❌`PUT /api/device/{deviceId}`
- ❌`DELETE /api/device/{deviceId}`

## DeviceControl

- ⚠️`GET /api/device/{deviceId}/control`
- ⚠️`PUT /api/device/{deviceId}/control`
- ❌`PUT /api/device/{deviceId}/control/async`

## DeviceControlStatus

- 🚧`GET /api/device/{deviceId}/control/status`
- 🚧`GET /api/household/{householdId}/device/control/status`
- 🚧`GET /api/device/{deviceId}/control/status/{requestId}`

## DeviceNeedsUpdate

- ❌`GET /api/device/needs-update`

## DevicePair

- ❌`GET /api/device/pairing`
- ❌`POST /api/device/{deviceId}/pair/{householdId}`
- ❌`POST /api/device/pair/{householdId}`

## DeviceReadiness

- 🚧`GET /api/device/{deviceId}/readiness`

## DeviceStatus

- 🚧`GET /api/device/{deviceId}/status`

## DeviceTag

- ✅`GET /api/device/{deviceId}/tag`
- ✅`GET /api/device/{deviceId}/tag/{tagId}`
- ✅`PUT /api/device/{deviceId}/tag/{tagId}`
- ✅`DELETE /api/device/{deviceId}/tag/{tagId}`
- ❌`PUT /api/device/{deviceId}/tag/{tagId}/async`
- ❌`DELETE /api/device/{deviceId}/tag/{tagId}/async`

## FoodType

- ❌`GET /api/food-type`
- ❌`GET /api/food-type/{foodTypeId}`

## Household

- ✅`GET /api/household`
- ❌`POST /api/household`
- ✅`GET /api/household/{householdId}`
- ❌`PUT /api/household/{householdId}`
- ❌`DELETE /api/household/{householdId}`

## HouseholdDevice

- ✅`GET /api/household/{householdId}/device`
- ✅`GET /api/household/{householdId}/device/{deviceId}`

## HouseholdInvite

- ❌`GET /api/household/{householdId}/invite`
- ❌`POST /api/household/{householdId}/invite`
- ❌`GET /api/household/{householdId}/invite/{inviteId}`
- ❌`PUT /api/household/{householdId}/invite/{inviteId}`
- ❌`DELETE /api/household/{householdId}/invite/{inviteId}`
- ❌`POST /api/household/{householdId}/invite/{inviteId}/resend`

## HouseholdPet

- ✅`GET /api/household/{householdId}/pet`
- ✅`GET /api/household/{householdId}/pet/{petId}`

## HouseholdUser

- ✅`GET /api/household/{householdId}/user`
- ✅`GET /api/household/{householdId}/user/{userId}`
- ❌`PUT /api/household/{householdId}/user/{userId}`
- ❌`DELETE /api/household/{householdId}/user/{userId}`

## Image

- ❌`GET /api/photo/{photoId}/image/{imageHash}`

## Info

- ⚠️`GET /api/info`

## Invite

- ❌`GET /api/invite`
- ❌`GET /api/invite/{inviteId}`
- ❌`POST /api/invite/{inviteCode}/accept`
- ❌`POST /api/invite/{inviteCode}/reject`

## Language

- 🚧`GET /api/language`
- 🚧`GET /api/language/{languageId}`

## Me

- 🚧`GET /api/me`
- ❌`PUT /api/me`
- ❌`DELETE /api/me`
- ❌`PUT /api/me/accept-terms`
- ❌`POST /api/me/delete`

## MeClient

- 🚧`GET /api/me/client`
- ❌`POST /api/me/client`

## MeStart

- ✅`GET /api/me/start`

## Notification

- 🚧`GET /api/notification`

## Pet

- ✅`GET /api/pet`
- ❌`POST /api/pet`
- ✅`GET /api/pet/{petId}`
- ❌`PUT /api/pet/{petId}`
- ❌`DELETE /api/pet/{petId}`

## PetCondition

- 🚧`GET /api/pet/{petId}/condition`
- 🚧`GET /api/pet/{petId}/condition/{conditionId}`
- ❌`PUT /api/pet/{petId}/condition/{conditionId}`
- ❌`DELETE /api/pet/{petId}/condition/{conditionId}`

## PetDashboard

- 🚧`GET /api/dashboard/pet`

## PetInsight

- 🚧`GET /api/pet/{petId}/insight`

## PetPosition

- ✅`GET /api/pet/position/{deviceId}`
- ✅`GET /api/pet/{petId}/position/{deviceId}`
- ✅`POST /api/pet/{petId}/position`

## PetStatus

- 🚧`GET /api/pet/status/{deviceId}`
- 🚧`GET /api/pet/{petId}/status/{deviceId}`

## Photo

- ❌`GET /api/photo`
- ❌`POST /api/photo`
- ❌`GET /api/photo/{photoId}`
- ❌`PUT /api/photo/{photoId}`
- ❌`DELETE /api/photo/{photoId}`

## Product

- 🚧`GET /api/product`
- 🚧`GET /api/product/{productId}`

## ReportHouseholdPet

- 🚧`GET /api/report/household/{householdId}/pet/{petId}/aggregate`
- 🚧`GET /api/report/household/{householdId}/pet/{petId}`
- 🚧`GET /api/report/household/{householdId}/pet/{petId}/device/{deviceId}`

## Species

- 🚧`GET /api/species`
- 🚧`GET /api/species/{speciesId}`

## Start

- ❌`GET /api/start`

## Tag

- 🚧`GET /api/tag`
- 🚧`GET /api/tag/{tagId}`

## TagDevice

- 🚧`GET /api/tag/{tagId}/device`
- 🚧`GET /api/tag/{tagId}/device/{deviceId}`

## Timeline

- 🚧`GET /api/timeline`
- 🚧`GET /api/timeline/household/{householdId}`
- 🚧`GET /api/timeline/household/{householdId}/device`
- 🚧`GET /api/timeline/household/{householdId}/pet`
- 🚧`GET /api/timeline/household/{householdId}/user`

## Timezone

- 🚧`GET /api/timezone`
- 🚧`GET /api/timezone/{timezoneId}`

## Translation

- ❌`GET /api/translation`
- ❌`GET /api/translation/{language}`

## User

- 🚧`GET /api/user/{userId}`

## UserSetting

- 🚧`GET /api/me/settings`
- ❌`POST /api/me/settings`
- 🚧`GET /api/me/settings/{key}`
- ❌`PUT /api/me/settings/{key}`

