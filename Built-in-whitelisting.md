This addon has an integrated whitelist which is enabled by default. It is based on the installed whitelist on the server.
The whitelist protects connected clients from streaming malicious content from arbitrarily URLs.

## What does it protect against?
This protection will help against these threats, but limited to:

- IP Grabbers, an attack vector used for DDoS attacks on clients.
- Malware that could abuse a vulnerability in GMod or the BASS sound engine.
- Unwanted, inappropriate or even illegal content.
- Other untrustworthy sources.

## Who can change the whitelist?
Only admins on the server can change it for their server. This includes adding, deleting or changing entries, including stock ones.

## How to change the whitelist
You change it by editing the playlist files.

This can be done in these ways:
- Use playlist editor Changes apply immediately.
- Use the quick whitelist options. Changes apply immediately.
- Edit the playlists manually. Changes do not apply immediately. Needs `sv_streamradio_url_whitelist_reload` to be run or a server restart to take effect.

## Can this be disabled.
Yes, but I would not recommend to do so. The ConVar is: `sv_streamradio_url_whitelist_enable 0/1`

## What is CFC Client HTTP Whitelist?
CFC Client HTTP Whitelist is a third party addon for protection against potential or dangerous

## Does it interfere with CFC Client HTTP Whitelist?
No, it does not. However when "CFC Client HTTP Whitelist" is installed, the addon will checks all requests against the CFC Client HTTP Whitelist too. If the CFC Whitelist passes an URL it will also pass the built in whitelisting. If CFC does not pass an 

there is addional logic in this addon th 