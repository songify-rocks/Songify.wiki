# Spotify setup

Songify uses the Spotify Web API. For reliability, **create your own app** on the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard/applications).

## Redirect URI

Add this **exact** redirect URI to your Spotify app (**Edit Settings → Redirect URIs → Save**):

`http://127.0.0.1:4002/auth`

## In Songify

1. Open **Settings → Spotify**.  
2. Paste **Client ID**.
5. Use **Link** to sign in to Spotify.  

**Song requests** require an active **Spotify Premium** subscription on the linked account.