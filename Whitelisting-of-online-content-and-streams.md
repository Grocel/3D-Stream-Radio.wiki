The 3D Stream Radio addon has an integrated whitelist which is enabled by default. It is based on the installed whitelist on the server.
The whitelist protects connected clients from streaming malicious content from arbitrarily URLs.

# Whitelisting FAQ

## What does it protect against?
This protection will help against these (not limited to) threats:

- IP Grabbers, a preparatory attack vector used for subsequent DDoS attacks on clients.
- Malware that could abuse a vulnerability in GMod or the BASS sound engine.
- Unwanted, inappropriate or even illegal content.
- Other untrustworthy sources.

The built-in protection applies to this radio addon only, not any other addon you might have installed.

## When is the whitelist active?
The whitelist is multiplayer only. It is active on listen servers and dedicated servers. It only applies for online URLs (e.g. `https://...`). For local file paths it is NOT active, because there are no external HTTP requests to be send.

### CFC Client HTTP Whitelist
When the CFC Client HTTP Whitelist is installed the builtin whitelist is disabled, unless ConVar `sv_streamradio_url_whitelist_enable_on_cfcwhitelist` has been set to 1.

## Who can change the whitelist?
Only admins on the server can change it for their server. This includes adding, deleting or changing entries. This also works for included stock playlist entries.

## How to change the whitelist
You change it by editing the playlist files.

This can be done in these ways:
- Use playlist editor Changes apply immediately.
- Use the quick whitelist options. Changes apply immediately.
- Edit the playlists manually. Changes do not apply immediately. Needs `sv_streamradio_url_whitelist_reload` to be run or a server restart to take effect.

### CFC Client HTTP Whitelist
In addition when the CFC Client HTTP Whitelist is installed, the client can change the settings for their own client. Please refer to the documentation of that addon for details. Server owners can put additional server level whitelist entries in this CFC Client HTTP Whitelist as well.

Remember playlist entries added to the radio addon, do not and can not extend the whitelist from the CFC addon. 

## Does it support wildcards or patterns?
No, it doesn't. It only supports direct URL entries. Please use CFC Client HTTP Whitelist if you need more advanced whitelisting features. Make sure you have read its documentation before using it.

## Can this be disabled?
Yes, but I would not recommend to do so. The ConVar is: `sv_streamradio_url_whitelist_enable 0/1` (Server/Admin only)
The client can NOT disable it for them selfies.

## Will I remove the whitelisting from this addon?
No, I will not remove it from this addon. It is here to stay. Please don't ask me to have it removed. If you got issues, properly report them and I will see if I can take care of them.

## What is CFC Client HTTP Whitelist?
CFC Client HTTP Whitelist (in short "CFC Whitelist") is a third party addon for protection against potential or dangerous HTTP requests. It applies its protection on every addon you might have installed, not this radio addon. This radio addon does not ship with this security addon, but it officially supports it. The radio addon does not and MUST NOT change CFC Whitelist's settings. So please refer to the documentation of the CFC Whitelist addon if you need to change something about it.

You can get it here: https://github.com/CFC-Servers/cfc_cl_http_whitelist

## Does it work with CFC Client HTTP Whitelist?
Yes.

## Does it work without CFC Client HTTP Whitelist?
Yes.

## Does it interfere with CFC Client HTTP Whitelist in any other way?
No, it does not. However when "CFC Client HTTP Whitelist" is installed, the addon will checks all requests against the CFC Client HTTP Whitelist too. If the CFC Whitelist passes an URL it will also skip and pass the built-in whitelisting.

If it doesn't pass it will check the built-in whitelisting, which is probably not consistent with CFC Whitelist. If it doesn't pass add the URL you want to whitelist to both whitelist systems. You may want to refer to the documentation of the CFC Whitelist addon.

## How are the checks done?
Only online sources will be checked. It is prioritized like this:

### Without CFC Client HTTP Whitelist installed
The client will ask the server if it is in a playlist file. Don't worry, results are cached on client and server.

### With CFC Client HTTP Whitelist installed
1. The client will check it against CFC Client HTTP Whitelist. It gives a pass when CFC Whitelist allows the request.
2. The client will ask the server if it is in a playlist file. Don't worry, results are cached on client and server.
3. The client will check it against CFC Client HTTP Whitelist again, but on an internal level before the actual HTTP/Streaming request.
