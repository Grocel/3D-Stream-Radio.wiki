This list below descriptes the ConVars and ConCommands of this addon for server and client. Using them requires you to know how to use the console of source games. All serverside commands are admin only and have to be entered on the server via direct access, remote tools, RCON or admin mods.


## Server

ConVar `sbox_maxstreamradio <number>`
  - Set the maximum count of radios that can be spawned per player.
  - Default: 5

ConVar `sv_streamradio_url_whitelist_enable 0/1`
  - Disables or enables the Stream URL whitelist. When enabled only URLs listed in playlists can be played. DATA SECURITY: Keep it enabled for better server security.
  - 1 = Enable, 0 = Disable, Default: 1

ConVar `sv_streamradio_max_spectrums <number>`
  - Sets the maximum count of radios that can have advanced wire outputs such as FFT spectrum or song tags. -1 = Infinite, 0 = Off, Default: 5
  - _Needs gm_bass3 installed on the server to work._

ConCommand `sv_streamradio_rebuildplaylists`
  - Recreates the default playlists.

ConCommand `sv_streamradio_resetplaylists`
  - Deletes ALL of the playlists and recreates the default ones.

ConCommand `sv_streamradio_rebuildplaylists_community`
  - Recreates the default playlists inside the community folder.
  - Also see: [Cummunity submissions](http://steamcommunity.com/workshop/filedetails/discussion/246756300/537402115092833733/)

ConCommand `sv_streamradio_resetplaylists_community`
  - Deletes all playlists inside the community folder and recreates the default ones.
  - Also see: [Cummunity submissions](http://steamcommunity.com/workshop/filedetails/discussion/246756300/537402115092833733/)

ConVar `sv_streamradio_rebuildplaylists_community_auto 0/1/2`
  - Set how the community playlists are rebuild on game start. 0 = Off, 1 = Rebuild only, 2 = Delete and rebuild, Default: 1
  - If it's active then you can no longer save or change playlist files in the community folder. This is to prevent confusion and data loss on game start.
  - Also see: [Cummunity submissions](http://steamcommunity.com/workshop/filedetails/discussion/246756300/537402115092833733/)

ConVar `sv_streamradio_playlist_filesystem_backlist <list>`
  - Set the list playlist filesystems to be disabled by type, name or id. Empty by default.
  - Entries are seperated by pipe ('|') or comma (',').
  - See info_streamradio_playlist_filesystem_list for details.

ConCommand `sv_streamradio_cacheclear`
  - Clears the file cache on the server side.
  - _Needs gm_bass3 installed on the server to work._

ConCommand `sv_streamradio_playlisteditor_reset`
  - Resets the playlist editor.
  - Can be used to make it usable again when it was stuck after errors etc.

ConCommand `sv_streamradio_url_whitelist_reload`
  - Reloads the whitelist from installed playlists.

## Client

ConVar `cl_streamradio_mute 0/1`
  - Mutes all radios when set to 1.
  - Default: 0
  - _Do not confuse with `streamradio_mute`, that is a toolgun setting for spawning radio._

ConVar `cl_streamradio_mutedistance <number>`
  - Mutes all radios which are further away than the given units.
  - Min: 500, Max: 5000, Default: 2000

ConVar `cl_streamradio_drawdistance <number>`
  - Stops redrawing on radios which are further away than the given units.
  - Min: 400, Max: 4000, Default: 1000

ConVar `cl_streamradio_spectrumdistance <number>`
  - Stops FFT spectrum redrawing on radios which are further away than the given units.
  - Min: 250, Max: 2500, Default: 500

ConVar `cl_streamradio_showcursor 0/1`
  - Enables the cursor in the GUI when set to 1.
  - Default: 0

ConVar `cl_streamradio_no3dsound 0/1`
  - Disables 3D sound for all radios when set to 1.
  - Default: 0

ConCommand `cl_streamradio_playlisteditor`
  - Opens the playlist editor.
  - Has `+/-cl_streamradio_playlisteditor` for key bindings.
  - Admin only.

ConVar `cl_streamradio_volume`
  - Set the global volume factor for all radios.
  - Default: 1, Min: 0, Max: 1 or 10
 - _Do not confuse with `streamradio_volume`, that is a toolgun setting for spawning radio._

ConVar `cl_streamradio_coveredvolume`
  - Set the volume factor of radios that are behind walls.
  - Default: 0.33, Min: 0, Max: 1

ConCommand `cl_streamradio_cacheclear`
  - Clears the file cache on the client side.

## Shared

ConVar `info_streamradio_errorcode <number|string>`
  - Prints information of the given error code/name.

ConVar `info_streamradio_playlist_filesystem_list`
  - Shows a list of loaded playlist filesystems.

ConCommand `debug_streamradio_dump_nwstringtable`
  - Dumps the network string table in context to the addon.
  - Developer ConCommand. Admin only. Needs `sv_cheats 1` on client.

ConCommand `debug_streamradio_dump_nwstringtable_code`
  - Dumps `AddNetworkString` code for pasting into `lua\streamradio_core\net.lua`, useful developing this addon.
  - Developer ConCommand. Admin only. Needs `sv_cheats 1` on client.
