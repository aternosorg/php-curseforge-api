# File

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | The file id |
**game_id** | **int** | The game id related to the mod that this file belongs to |
**mod_id** | **int** | The mod id |
**is_available** | **bool** | Whether the file is available to download |
**display_name** | **string** | Display name of the file |
**file_name** | **string** | Exact file name |
**release_type** | [**\Aternos\CurseForgeApi\Model\FileReleaseType**](FileReleaseType.md) |  |
**file_status** | [**\Aternos\CurseForgeApi\Model\FileStatus**](FileStatus.md) |  |
**hashes** | [**\Aternos\CurseForgeApi\Model\FileHash[]**](FileHash.md) | The file hash (i.e. md5 or sha1) |
**file_date** | **\DateTime** | The file timestamp |
**file_length** | **int** | The file length in bytes |
**file_size_on_disk** | **int** | The file&#39;s size on disk | [optional]
**download_count** | **int** | The number of downloads for the file |
**download_url** | **string** |  |
**game_versions** | **string[]** | List of game versions this file is relevant for |
**sortable_game_versions** | [**\Aternos\CurseForgeApi\Model\SortableGameVersion[]**](SortableGameVersion.md) | Metadata used for sorting by game versions |
**dependencies** | [**\Aternos\CurseForgeApi\Model\FileDependency[]**](FileDependency.md) | List of dependencies files |
**expose_as_alternative** | **bool** |  | [optional]
**parent_project_file_id** | **int** |  | [optional]
**alternate_file_id** | **int** |  |
**is_server_pack** | **bool** |  |
**server_pack_file_id** | **int** |  | [optional]
**is_early_access_content** | **bool** |  | [optional]
**early_access_end_date** | **\DateTime** |  | [optional]
**file_fingerprint** | **int** |  |
**modules** | [**\Aternos\CurseForgeApi\Model\FileModule[]**](FileModule.md) |  |
**cooking_info** | [**\Aternos\CurseForgeApi\Model\CookerInfo**](CookerInfo.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
