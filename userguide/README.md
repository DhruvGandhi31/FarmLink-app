# FarmLink user guide

FarmLink helps farmers give or sell surplus produce to nearby charities before it spoils. A farmer
photographs the produce, an AI model estimates its condition and shelf life, and the farmer
publishes a listing. A charity finds the listing, claims it and collects it in person. At pickup
the charity scans the QR code on the farmer's phone, confirms the donation or payment, and both
sides see the result in their stats.

This guide walks through that core journey once, end to end:

```text
Create accounts → Farmer posts surplus (photo → AI estimate → listing) → Charity claims it
→ Farmer shows the Deal QR → Charity scans it and confirms the donation or payment → Completed
```

Every screenshot and animation below was captured from the FarmLink Android app (version 2.0),
using two demo accounts: **Green Valley Farm** (Farmer) and **Hope Kitchen** (Charity / client).

## Quick start

| I am a… | Follow these steps |
| --- | --- |
| **Farmer** with surplus produce | [1. Create an account](#1-create-an-account) → [3. Photo and AI estimate](#3-take-a-photo-and-get-an-ai-estimate) → [4. Post the listing](#4-add-the-details-and-post-the-listing) → [6. Show the Deal QR at pickup](#6-farmer-show-the-deal-qr) |
| **Charity / client** looking for food | [1. Create an account](#1-create-an-account) → [5. Find and claim a listing](#5-find-a-listing-and-claim-it) → [7. Scan the QR and confirm](#7-charity-scan-the-qr-and-confirm) |

**Words you'll see in the app**

- **Locked-in**: a charity has claimed the listing, so it is reserved for them and hidden from
  other charities.
- **Deal QR**: the code on the farmer's phone that the charity scans at pickup to prove the
  handover.
- **Donation**: the farmer gives the produce away for free instead of selling it.

## Contents

- [Quick start](#quick-start)
- [Before you start](#before-you-start)
- [1. Create an account](#1-create-an-account)
- [2. Log in](#2-log-in)
- [Farmer: post surplus produce](#farmer-post-surplus-produce)
  - [3. Take a photo and get an AI estimate](#3-take-a-photo-and-get-an-ai-estimate)
  - [4. Add the details and post the listing](#4-add-the-details-and-post-the-listing)
- [Charity: find and claim produce](#charity-find-and-claim-produce)
  - [5. Find a listing and claim it](#5-find-a-listing-and-claim-it)
- [Pickup: confirm the collection](#pickup-confirm-the-collection)
  - [6. Farmer: show the Deal QR](#6-farmer-show-the-deal-qr)
  - [7. Charity: scan the QR and confirm](#7-charity-scan-the-qr-and-confirm)
  - [8. See the result](#8-see-the-result)
- [Signing out](#signing-out)
- [Troubleshooting](#troubleshooting)

## Before you start

- **The app.** Open FarmLink in the Expo Go app on your Android phone or iPhone, as described in
  the [project README](../README.md#setup-and-run-instructions). The steps are the same on both.
- **An internet connection.** Accounts, listings, photos and the AI estimate are all online. If
  the connection drops, FarmLink keeps showing what it already loaded and tells you to reconnect.
- **Two accounts to try the whole journey**, one Farmer and one Charity / client. Use two phones,
  or one phone and sign out between roles (see [Signing out](#signing-out)). To skip sign-up, log
  in with the ready-made [demo accounts](../README.md#demo-accounts-and-test-data) shown in this
  guide: Green Valley Farm and Hope Kitchen.
- **Permissions.** Allow **photos** (profile and produce photos), **camera** (produce photos and
  QR scanning), **location** (pickup map) and **notifications** (in-app alerts) when Android asks.
- **Language.** The Welcome screen has a **Language** choice: **System default**, **English**,
  **繁體中文** or **Español**. This guide uses English.
- **Payments are pretend.** FarmLink uses a demo checkout: no real money moves, and no card
  details are stored or sent anywhere.
- **Notifications appear inside the app** while it is open. FarmLink does not send alerts to a
  closed app in this version.
- FarmLink always opens on the **Welcome** screen. If you already have an account, tap **Log in**.

<img src="images/welcome.png" width="260" alt="FarmLink welcome screen with Log in, Create an account and the Language choice">

## 1. Create an account

1. On the Welcome screen, tap **Create an account**.
2. Enter your **Full name or organisation** (shown to the people you trade with).
3. Enter your **Primary location** (a town, suburb or pickup area), or tap **Use current GPS
   location** to fill it in automatically.
4. Enter your **Email** and a **Password** of at least 6 characters. The strength bar shows how
   strong it is, and **Confirm password** shows **✓ Passwords match.** when both agree.
5. Under **I am joining as**, choose **Farmer** (to share surplus) or **Charity / client** (to
   rescue food).
6. Tap **Add headshot**. A profile photo is required. Choose a photo (tap **Done** if your phone
   asks), adjust the square crop and tap **Crop**. The label changes to **Change headshot**.
7. Tap **Create account**. You land on the home screen for your role.

<table>
  <tr>
    <td><img src="images/01-sign-up.gif" width="260" alt="Animation: filling in the sign-up form as Hope Kitchen, choosing Charity / client, adding a headshot and creating the account"></td>
    <td><img src="images/sign-up-form.png" width="260" alt="Completed sign-up form with the Charity / client role selected and the HK headshot added"></td>
    <td><img src="images/charity-home.png" width="260" alt="Charity home screen for Hope Kitchen"></td>
  </tr>
  <tr>
    <td align="center">Signing up</td>
    <td align="center">The completed form</td>
    <td align="center">Charity / client home</td>
  </tr>
</table>

> Your role decides which screens you see: farmers get **Listings** and **Sales**, while charities
> get **Browse** and **Pickups**. Choose carefully; the role is set when the account is created.

## 2. Log in

1. On the Welcome screen, tap **Log in**.
2. Enter your email and password, then tap **Log in**. FarmLink shows **Welcome back** while it
   signs you in.
3. Forgot your password? Tap **Forgot password?** and FarmLink emails you a reset link.

<table>
  <tr>
    <td><img src="images/02-log-in.gif" width="260" alt="Animation: logging in as the farmer and arriving at the farmer home screen"></td>
    <td><img src="images/farmer-home.png" width="260" alt="Farmer home screen for Green Valley Farm with the Post surplus button"></td>
  </tr>
  <tr>
    <td align="center">Logging in</td>
    <td align="center">Farmer home</td>
  </tr>
</table>

## Farmer: post surplus produce

### 3. Take a photo and get an AI estimate

1. On the farmer home screen, tap **+ Post surplus**.
2. Tap **Open camera assistant**.
3. Frame the produce and tap the round **shutter** button to take a photo, or tap the **gallery**
   button (next to the shutter) to choose an existing photo.
4. FarmLink shows **Analysing produce…** while it uploads the photo and runs the AI model.
5. On **Estimate ready**, check the result: the produce it recognised, the estimated shelf life,
   a suggested **Condition** and the model's **Confidence**.
6. If the suggested condition is wrong, tap the one that fits better. You always have the final
   say; the AI never publishes anything by itself.
7. Tap **Confirm estimate** to return to the listing form, or **Retake photo** to try again.

<table>
  <tr>
    <td><img src="images/03-photo-ai-estimate.gif" width="260" alt="Animation: opening the camera assistant, choosing a carrot photo from the gallery, and receiving the AI estimate"></td>
    <td><img src="images/camera-assistant.png" width="260" alt="Camera assistant with the shutter button and the gallery button"></td>
    <td><img src="images/ai-estimate.png" width="260" alt="Estimate ready screen: Carrot, 21 days shelf life, Excellent condition, 70% confidence"></td>
  </tr>
  <tr>
    <td align="center">Photo to estimate</td>
    <td align="center">Camera assistant</td>
    <td align="center">Review the estimate</td>
  </tr>
</table>

> The first estimate after a quiet period can take up to about a minute while the AI server starts.
> FarmLink starts it in the background when a farmer logs in, so it is usually ready by the time
> you take the photo.

### 4. Add the details and post the listing

1. Back on the form, the estimate appears under **Camera AI estimate**. You can edit the **AI
   description** to add context for charities.
2. Fill in **Produce type** (for example *Carrots*) and **Quantity** (for example *20 kg*).
3. Tap **Deadline** (**Choose a date**) and pick the last day the produce can be collected. Days
   before today are greyed out.
4. Under **Pickup location for this listing**, type the street address, suburb and state and tap
   **🔎 Find on Map**, or tap **📍 Use Current Location**.
5. Check the pin on the map. Drag it if the pickup point is not exactly right, then tap **Confirm
   Pickup Location**. The label changes to **✓ Pickup location confirmed**. A listing cannot be
   posted until the location is confirmed.
6. Enter the **Price (AUD)** as a number, such as *5* or *5.50*. To give the produce away, you
   can turn the sale into a donation at pickup (see [step 6](#6-farmer-show-the-deal-qr)).
7. Optionally add **Pickup instructions** (for example *Collect from the side gate*).
8. Leave **Let charities contact me directly** on to accept messages straight away, or turn it off
   to approve contact requests first.
9. Tap **Post Listing**. On **Hurray!**, tap **View Listing** to see your live listing.

<table>
  <tr>
    <td><img src="images/04-post-listing.gif" width="260" alt="Animation: entering produce details, choosing a deadline, finding the pickup address on the map, confirming it and posting"></td>
    <td><img src="images/calendar.png" width="260" alt="Deadline calendar for October 2026 with past days greyed out"></td>
    <td><img src="images/pickup-map.png" width="260" alt="Pickup location found on the map with a pin and a Confirm Pickup Location button"></td>
  </tr>
  <tr>
    <td align="center">Details and posting</td>
    <td align="center">Choose the deadline</td>
    <td align="center">Confirm the map pin</td>
  </tr>
  <tr>
    <td><img src="images/listing-form.png" width="260" alt="Completed listing form with the location confirmed, a price of 5 AUD and pickup instructions"></td>
    <td><img src="images/listing-posted.png" width="260" alt="Hurray! Your listing has been posted"></td>
    <td><img src="images/farmer-listing.png" width="260" alt="The published Carrots listing with photo, AI estimate and transaction flow"></td>
  </tr>
  <tr>
    <td align="center">Ready to post</td>
    <td align="center">Listing posted</td>
    <td align="center">Your live listing</td>
  </tr>
</table>

Your listing is now **Available**. The **Transaction flow** on the listing shows its progress:
*Published* → *Locked-in* (claimed by a charity) → *QR Verified* (collected).

## Charity: find and claim produce

### 5. Find a listing and claim it

1. Log in with your Charity / client account.
2. Tap **Browse nearby listings** on the home screen (or the **Browse** tab).
3. Search by produce or farm name, or sort with **Nearest**, **Price: low to high**, **Largest
   qty** or **Closing soon**. Tap a listing to open it.
4. Check the photo, collection deadline, AI estimate and pickup address. Tap **🗺️ Open directions**
   for a route, **💬 Contact** to message the farm, or **Claim Listing** to reserve it.
5. On **Claimed!**, the listing is reserved for you. **Chat with the farm** to arrange the pickup.

<table>
  <tr>
    <td><img src="images/05-browse-and-claim.gif" width="260" alt="Animation: opening the Carrots listing from Browse, claiming it and arriving at Claimed!"></td>
    <td><img src="images/browse-search.png" width="260" alt="Available Listings filtered by the search term Carrots"></td>
    <td><img src="images/charity-listing.png" width="260" alt="Carrots listing as seen by a charity, with the AI estimate and the farm's name"></td>
  </tr>
  <tr>
    <td align="center">Browse and claim</td>
    <td align="center">Search and sort</td>
    <td align="center">Listing details</td>
  </tr>
  <tr>
    <td><img src="images/claimed.png" width="260" alt="Claimed! screen with Scan farmer's QR, Chat with the farm and Back to listings"></td>
    <td><img src="images/charity-pickup-confirmation.png" width="260" alt="Pickup confirmation screen: Reserved, awaiting pickup, with Open directions and Scan QR to confirm pickup"></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">Claimed!</td>
    <td align="center">Your reserved pickup</td>
    <td></td>
  </tr>
</table>

Only one charity can claim a listing. Once you claim it, it is **Locked-in** for you and no
longer available to others. You can find it again at any time under **Pickups**: tap **▧ Open**
to see the pickup details, directions and the scan button.

> **Collect by the listing's deadline.** The pickup QR code works until the end of the deadline
> day shown on the listing (and always for at least 24 hours after the claim). If you can't make
> it in time, see [Troubleshooting](#troubleshooting).

## Pickup: confirm the collection

At pickup, the **farmer shows a QR code** and the **charity scans it**. The scan records that the
produce was collected; the charity then confirms the donation or payment, which completes the sale.

### 6. Farmer: show the Deal QR

1. Open the **Sales** tab. The sale is under **Locked-in**; tap **▧ Open**.
2. The **Deal QR** screen shows the QR code and its text code (for example
   `FL-ALMG5W-SRBY3G-E7MYB6`). Show this screen to the charity.
3. Optional: under **Payment terms**, change the amount, or tap **Make this a donation** to give
   the produce away. Tap **Save terms**. In this example the farm donates the carrots, so the
   button now reads **Use payment amount** (tap it to switch back to a sale).

<table>
  <tr>
    <td><img src="images/06-deal-qr.gif" width="260" alt="Animation: farmer opens Sales, opens the locked-in sale, marks it as a donation and saves the terms"></td>
    <td><img src="images/deal-qr.png" width="260" alt="Deal QR screen with the QR code, its text code and the Payment terms"></td>
    <td><img src="images/deal-qr-donation.png" width="260" alt="Deal QR after choosing donation: the button now reads Use payment amount"></td>
  </tr>
  <tr>
    <td align="center">Show the Deal QR</td>
    <td align="center">Deal QR and payment terms</td>
    <td align="center">Marked as a donation</td>
  </tr>
</table>

### 7. Charity: scan the QR and confirm

1. Open the **Pickups** tab, tap **▧ Open** on the pickup, then tap **Scan QR to confirm pickup**.
2. Point the camera at the farmer's Deal QR. If the camera cannot read it, type the code shown under
   the QR into **Enter the QR code shown at pickup** and tap **Confirm entered code**.
3. On **Confirm & Pay**, check the transaction summary, then:
   - for a donation, tap **Confirm donation**;
   - for a priced sale, enter the **demo card** details and tap **Pay** *(amount)* **(demo)**.
     This is a mock checkout for testing: any 16-digit number (for example
     `4242 4242 4242 4242`), any future expiry (MM/YY) and any 3-digit CVC will do. No card
     details are stored or sent anywhere.
4. **Collected!** confirms the pickup. The listing and the sale are now completed for both of you.

If you leave before confirming, open the pickup again from **Pickups** and tap **Continue to
payment / donation**. Once the QR has been scanned, the sale can no longer be cancelled.

<table>
  <tr>
    <td><img src="images/07-confirm-pickup.gif" width="260" alt="Animation: charity opens the pickup, enters the QR code, confirms the donation and sees Collected!"></td>
    <td><img src="images/enter-code.png" width="260" alt="Scan Deal QR screen with the camera view and the pickup code typed in"></td>
    <td><img src="images/confirm-and-pay.png" width="260" alt="Confirm and Pay screen showing Carrots, 20 kg, Green Valley Farm, Donation, with a Confirm donation button"></td>
  </tr>
  <tr>
    <td align="center">Confirm the pickup</td>
    <td align="center">Scan or type the code</td>
    <td align="center">Confirm the donation</td>
  </tr>
</table>

### 8. See the result

Both dashboards update straight away: the farmer's home screen counts the completed sale, the
produce sold and the waste diverted; the charity's counts the produce procured and the meals
supported, and the collection appears under **Pickups → Completed**.

<table>
  <tr>
    <td><img src="images/collected.png" width="260" alt="Collected! QR verified, sale confirmed, Carrots donation"></td>
    <td><img src="images/farmer-home-after.png" width="260" alt="Farmer home after the pickup: 1 completed sale, 20 kg produce sold, 20 kg waste diverted"></td>
    <td><img src="images/charity-pickups.png" width="260" alt="Charity Pickups tab showing the Carrots collection as completed"></td>
  </tr>
  <tr>
    <td align="center">Collected!</td>
    <td align="center">Farmer stats updated</td>
    <td align="center">Charity's completed pickup</td>
  </tr>
</table>

That is the whole FarmLink journey: surplus produce went from the farm to a charity instead of
landfill, with the condition estimated, the collection verified and the outcome recorded.

## Signing out

Open the **Profile** tab, scroll to the bottom, tap **Sign out** and confirm with **SIGN OUT**.
Profile is also where you change your headshot, location, notification settings and preferred
distance.

<img src="images/profile-sign-out.png" width="260" alt="Profile tab with notification settings, distance preference and the Sign out button">

## Troubleshooting

| What you see | What to do |
| --- | --- |
| *Looks like network connectivity is gone. Can we retry?* or a red notice starting *Internet connection is broken* | Reconnect to Wi-Fi or mobile data, then try again. While offline you can still see listings, sales and messages that were already loaded, but you can't post, claim, scan, pay or save changes. Pull down on a list to refresh it once you're back online. |
| *Reconnect to Internet in order to send message successfully.* | Your message wasn't sent. Reconnect, then send it again. |
| *Location permission is needed to find this address on the map.* | Allow location for FarmLink when Android asks, or in **Settings → Apps → FarmLink → Permissions**, then tap **🔎 Find on Map** again. |
| *Could not verify this address. Please try a nearby landmark or use GPS and adjust the map pin.* | Include the suburb and state (for example *Sydney NSW*), try a nearby landmark, or tap **📍 Use Current Location** and drag the pin. |
| **Please check the required fields** when posting | The message lists what is missing, such as *Please find and confirm the pickup location on the map.* or *Please choose a pickup deadline.* Fix each item and tap **Post Listing** again. |
| *Price (AUD) must be a whole number or a decimal with up to two places.* | Enter the price as a number only, such as *5* or *5.50*, without a `$` sign or text. |
| **Analysing produce…** takes a long time, or *Couldn’t get an estimate* | The AI server may be starting up. Tap **Try again**. If it still fails, tap **Enter condition manually** and choose the condition yourself. |
| *This QR code does not match this transaction.* | The code belongs to a different sale. Check you opened the right pickup, then scan the farmer's Deal QR again or retype the code shown under it. |
| *This QR code is malformed.* | Only part of the code was read or typed. Scan the whole QR again, or type the full code, for example `FL-ALMG5W-SRBY3G-E7MYB6`. |
| *This QR code has expired because the pickup deadline has passed. Cancel the claim and contact the farmer.* | The listing's collection deadline has passed, so this code can no longer be used. Cancel the claim from **Pickups** (charity) or **Sales** (farmer), and use **Messages** to agree a new pickup with the farmer. |
| *Pickup has already been verified, so this can’t be cancelled.* | The produce has already been collected, so the sale can only be completed. The charity confirms the donation or payment from **Pickups → ▧ Open → Continue to payment / donation**. |
| A listing you expect is missing from **Browse** | Clear the search box. Listings that are already claimed or collected are no longer available to other charities. |

---

*Produce photo used in this guide: "Fresh Carrots" by Yerson Retamel, via
[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Fresh_Carrots.jpg), released under
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The HK and GV profile pictures are
plain initials badges made for these demo accounts.*
