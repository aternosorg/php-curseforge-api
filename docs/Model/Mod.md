# Mod

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | The mod id |
**game_id** | **int** | The game id this mod is for |
**name** | **string** | The name of the mod |
**slug** | **string** | The mod slug that would appear in the URL |
**links** | [**\Aternos\CurseForgeApi\Model\ModLinks**](ModLinks.md) |  |
**summary** | **string** | Mod summary |
**status** | [**\Aternos\CurseForgeApi\Model\ModStatus**](ModStatus.md) |  |
**download_count** | **int** | Number of downloads for the mod |
**is_featured** | **bool** | Whether the mod is included in the featured mods list |
**primary_category_id** | **int** | The main category of the mod as it was chosen by the mod author |
**categories** | [**\Aternos\CurseForgeApi\Model\Category[]**](Category.md) | List of categories that this mod is related to |
**class_id** | **int** | The class id this mod belongs to |
**authors** | [**\Aternos\CurseForgeApi\Model\ModAuthor[]**](ModAuthor.md) | List of the mod&#39;s authors |
**logo** | [**\Aternos\CurseForgeApi\Model\ModAsset**](ModAsset.md) |  |
**screenshots** | [**\Aternos\CurseForgeApi\Model\ModAsset[]**](ModAsset.md) | List of screenshots assets |
**videos** | [**\Aternos\CurseForgeApi\Model\ModAsset[]**](ModAsset.md) |  | [optional]
**main_file_id** | **int** | The id of the main file of the mod |
**latest_files** | [**\Aternos\CurseForgeApi\Model\File[]**](File.md) | List of latest files of the mod |
**supports_cross_platform** | **bool** | Whether the mod supports cross-platform play | [optional]
**latest_files_indexes** | [**\Aternos\CurseForgeApi\Model\FileIndex[]**](FileIndex.md) | List of file related details for the latest files of the mod |
**latest_early_access_files_indexes** | [**\Aternos\CurseForgeApi\Model\FileIndex[]**](FileIndex.md) | List of file related details for the latest early access files of the mod |
**date_created** | **\DateTime** | The creation date of the mod |
**date_modified** | **\DateTime** | The last time the mod was modified |
**date_released** | **\DateTime** | The release date of the mod |
**allow_mod_distribution** | **bool** | Is mod allowed to be distributed |
**game_popularity_rank** | **int** | The mod popularity rank for the game |
**is_available** | **bool** | Is the mod available for search. This can be false when a mod is experimental, in a deleted state or has only alpha files |
**thumbs_up_count** | **int** | The mod&#39;s thumbs up count |
**has_comments_enabled** | **bool** | Does the mod enable comments | [optional]
**rating_details** | [**\Aternos\CurseForgeApi\Model\RatingDetails**](RatingDetails.md) |  | [optional]
**server_affiliation** | [**\Aternos\CurseForgeApi\Model\ServerAffiliation**](ServerAffiliation.md) |  | [optional]
**social_links** | [**\Aternos\CurseForgeApi\Model\SocialLink[]**](SocialLink.md) | The mod&#39;s social links | [optional]
**featured_project_tag** | [**\Aternos\CurseForgeApi\Model\ClientFeaturedProjectTag**](ClientFeaturedProjectTag.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
