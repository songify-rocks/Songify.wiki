
# Spotify Setup

## **1. Create a Spotify Developer App**

1. Go to the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard/applications) and log in.  
2. Click **Create an App**.  
3. Enter an **App Name** (e.g., `Songify`) and a short description.  
   ![Create App](https://github.com/user-attachments/assets/5bb5d56d-496e-4c0c-8c59-404077d33ff7)  
4. Set the **Redirect URI** to:
   ```
   http://127.0.0.1:4002/auth
   ```
   ![Redirect URI](https://github.com/user-attachments/assets/b5b7064d-a3bb-4a4c-bafa-d70ad2052896)  
5. **Important:** Click **Add** after entering the Redirect URI.  
6. Click **Save** to create the app.  
   ![Save App](https://github.com/user-attachments/assets/74affe06-279f-443f-893e-94ced9f1e531)

## **2. Get Your Client ID and Secret**

1. After creating your app, click **Settings** in the top-right corner.  
2. Copy the **Client ID**.  
3. Click **View client secret** to reveal and copy your **Client Secret**.  
   ![Client Secret](https://github.com/user-attachments/assets/02468aa4-558c-4077-80b0-2165142ec3d2)

## **3. Configure Spotify in Songify**

1. Open **Songify** and go to **Settings → Spotify**.  
2. Paste the **Client ID** and **Client Secret** into the corresponding fields.  
3. Select `127.0.0.1` from the dropdown next to the **Link** button.  
   ![Settings](https://github.com/user-attachments/assets/899e6c64-f2a3-4207-8678-84fb3b3b4071)

## **4. Link Your Spotify Account**

1. Click **Link** to authorize your Spotify account.  
2. Log in to Spotify (if prompted) and allow access.  
   ![Authorize](https://github.com/user-attachments/assets/0c3fc4ee-03cf-4b75-8743-303b7b66cfd4)

## **5. Verify the Connection**

Once linked successfully, you should see:
- Your Spotify **username**  
- Your **profile picture**  
  ![Verification](https://github.com/user-attachments/assets/c12ca59e-2ef2-4889-a79f-f4462c7a193e)

# Twitch Setup

To enable Twitch integration for song requests:

## **1. Log in with Twitch**

- Go to **Settings → Twitch** and click **Log in with Twitch**.  
  > 💡 By default, Songify opens Microsoft Edge. To use your system browser, go to **Settings → System → Use default web browser**.  
- Authorize Songify when prompted.

## **2. Redirect Confirmation**

After successful login, you’ll be redirected to a success page.

## **3. Optional: Use a Secondary Account**

- You may log in with a secondary (bot) account if desired.  
- Songify will ask whether to use the secondary account for chat actions.

# Song Requests

> ⚠️ Requires a **Spotify Premium** account.  
> Make sure you've completed the [Spotify](#spotify-setup) and [Twitch](#twitch-setup) setup first.

## **1. Configure Twitch Rewards**

1. Go to **Settings → Twitch → Rewards**.  
2. Enable the reward you'd like to use for song requests.

To create a new reward:

- Click the **+** button in the top right.  
- Enter the **Title**, **Prompt**, and **Cost**.  
- ⚠️ Make sure the reward name doesn’t clash with any existing ones.  
- Click **Create Reward** — you’ll be redirected to the Twitch dashboard to further customize it.

## **2. Enable Song Requests in Songify**

Go to **Settings → Song Requests** and enable the following:

- ✅ **Enable SR (Channel Points)** for the Channel Reward Option
- ✅ *(Optional)* **Enable `!ssr` command** in Commands Tab — if you want users to also request songs via chat  
- Define **allowed user levels** for both methods.  
- Set a **maximum request limit per user**, based on user level.

## **3. Connect the Twitch Chat Bot**

If it’s not already running, click **Connect** from the main window menu to activate the Twitch bot.

## **4. Test the Setup**

Trigger the Twitch reward or use the chat command to request a song.  
If configured correctly:
- The song will be added to the queue.  
- The bot will confirm the request in chat.
