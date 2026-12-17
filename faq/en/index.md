---
layout: default
title: FAQ
lang: en
---
<style>
  .page-title { font-size: 24px; font-weight: 700; margin-bottom: 20px; }
  .toc { background: #fafafa; border: 1px solid #e8e8e8; border-radius: 10px; padding: 20px 24px; margin-bottom: 32px; }
  .toc-title { font-size: 14px; font-weight: 700; margin-bottom: 10px; color: #666; }
  .toc ul { list-style: none; padding-left: 0; margin: 0; }
  .toc li { font-size: 14px; margin-bottom: 4px; }
  .toc a { color: #EE8514; text-decoration: none; }
  .toc a:hover { text-decoration: underline; }
  .toc > ul > li { margin-bottom: 2px; }
  .toc details > summary {
    font-size: 14px; font-weight: 600; color: #EE8514; cursor: pointer;
    list-style: none; padding: 5px 0; display: flex; align-items: flex-start; gap: 7px;
  }
  .toc details > summary::-webkit-details-marker { display: none; }
  .toc details > summary::before {
    content: "\25B6"; font-size: 9px; line-height: 2.1; color: #EE8514;
    flex: 0 0 auto; transition: transform .15s ease;
  }
  .toc details[open] > summary::before { transform: rotate(90deg); }
  .toc details > summary:hover { text-decoration: underline; }
  .toc details > ul { padding-left: 20px; margin: 2px 0 10px; }
  .toc details > ul > li { font-size: 13.5px; margin-bottom: 7px; line-height: 1.55; }
  .toc details a { color: #555; }
  .toc details a:hover { color: #EE8514; }
  .faq-body h2, .faq-body h3 { scroll-margin-top: 16px; }
  .faq-body h2 { font-size: 18px; font-weight: 700; margin: 32px 0 12px; padding-bottom: 8px; border-bottom: 2px solid #f0f0f0; }
  .faq-body h3 { font-size: 16px; font-weight: 700; margin: 20px 0 6px; color: #EE8514; }
  .faq-body h3::before { content: "Q. "; }
  .faq-body h3 + p::before { content: "A. "; font-weight: bold; }
  .faq-body p { font-size: 15px; margin-bottom: 12px; }
  .faq-body ul, .faq-body ol { padding-left: 24px; margin-bottom: 12px; font-size: 15px; }
  .faq-body li { margin-bottom: 4px; }
  .faq-body a { color: #EE8514; }
  .faq-body blockquote { background: #f5f5f5; border-left: 4px solid #EE8514; padding: 12px 16px; border-radius: 4px; margin-bottom: 12px; font-size: 14px; }
  .faq-body table { border-collapse: collapse; width: 100%; margin-bottom: 16px; font-size: 14px; }
  .faq-body th, .faq-body td { border: 1px solid #eee; padding: 8px 12px; }
  .faq-body th { background: #f9f9f9; }
  @media (max-width: 600px) {
    .page-title { font-size: 20px; }
    .toc { padding: 16px 18px; }
    .toc details > summary { font-size: 13.5px; }
    .toc details > ul > li { font-size: 13px; }
    .faq-body h2 { font-size: 16px; }
    .faq-body h3 { font-size: 15px; }
    .faq-body p, .faq-body ul, .faq-body ol { font-size: 14px; }
    .faq-body table { display: block; overflow-x: auto; -webkit-overflow-scrolling: touch; }
  }
</style>

<div class="page-title">FAQ</div>
{% include lang-tabs.html section="faq" lang="en" %}

<div class="toc">
  <div class="toc-title">📖 Contents</div>
  <ul>
    <li>
      <details>
        <summary>🐾 Getting Started</summary>
        <ul>
          <li><a href="#q-how-to-start">How do I get started?</a></li>
          <li><a href="#q-change-profile">Can I change my name, gender, or animal's name later?</a></li>
          <li><a href="#q-no-notifications">I'm not receiving notifications. How do I fix this?</a></li>
          <li><a href="#q-no-questions">I'm not receiving questions. What should I do?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>📝 Q&amp;A, Couple Quizzes &amp; Answers</summary>
        <ul>
          <li><a href="#q-see-results">How do I see the results?</a></li>
          <li><a href="#q-edit-answer">I answered by mistake. Can I redo it?</a></li>
          <li><a href="#q-quiz-draft">Can I save my Couple Quiz answers partway through?</a></li>
          <li><a href="#q-quiz-point-exchange">Can I exchange Riamo Points for Couple Quiz tickets?</a></li>
          <li><a href="#q-comment-notification">Will my partner be notified when I comment on an answer?</a></li>
          <li><a href="#q-partner-only-question">My partner received the latest question but I didn't. What should I do?</a></li>
          <li><a href="#q-past-answers-missing">My past answers and results disappeared. What should I do?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>📷 Album (Monthly Memories)</summary>
        <ul>
          <li><a href="#q-memory-when">When can I start adding this month's memory?</a></li>
          <li><a href="#q-memory-edit">Can I edit a memory I already added?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>📰 Monthly letter</summary>
        <ul>
          <li><a href="#q-monthly-letter-not-received">I didn't receive a Monthly letter. Why?</a></li>
          <li><a href="#q-monthly-letter-suspended">My Monthly letter keeps being skipped. Why?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>🛠 Settings &amp; Features</summary>
        <ul>
          <li><a href="#q-delivery-time">Can I change the question delivery time?</a></li>
          <li><a href="#q-logout">How do I log out?</a></li>
          <li><a href="#q-transfer-data">How do I transfer my data to a new device?</a></li>
          <li><a href="#q-link-sign-in">Can I sign in to the same account with both Apple and Google?</a></li>
          <li><a href="#q-unlink-sign-in">Can I unlink a sign-in method I've added?</a></li>
          <li><a href="#q-link-used-by-another">I see "This account is already used by another Riamo account and can't be added."</a></li>
          <li><a href="#q-fresh-start-screen">I signed in after a device change but it's starting from scratch. Why?</a></li>
          <li><a href="#q-cohabitation">Can I change my cohabitation status?</a></li>
          <li><a href="#q-future-anniversary">Can I set a future date for an anniversary?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>📅 Anniversaries</summary>
        <ul>
          <li><a href="#q-fixed-anniversary">Some anniversaries can't be deleted or renamed. Why?</a></li>
          <li><a href="#q-anniversary-order">I want to change the order of my anniversaries.</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>💌 Message Cards</summary>
        <ul>
          <li><a href="#q-card-edit">Can I edit or delete a message card that has already been sent?</a></li>
          <li><a href="#q-card-timezone">My partner and I live far apart. What time zone is used for the message card delivery time?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>🚪 Account Deletion &amp; Unpairing</summary>
        <ul>
          <li><a href="#q-delete-account">How do I delete my account?</a></li>
          <li><a href="#q-unpair">How do I unpair from my partner?</a></li>
          <li><a href="#q-partner-deleted">What happens if my partner deletes their account?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>💳 Subscription</summary>
        <ul>
          <li><a href="#q-sub-features">What features are included in the subscription?</a></li>
          <li><a href="#q-sub-both">Do both partners need a subscription?</a></li>
          <li><a href="#q-sub-contract">Where can I check my current plan and next renewal date?</a></li>
          <li><a href="#q-sub-cancel">How do I cancel my subscription?</a></li>
          <li><a href="#q-sub-cancel-timing">Will premium features stop immediately after cancelling?</a></li>
          <li><a href="#q-sub-after-cancel">Will I lose access to paid features I used (like Couple Quiz answers or added Wishlist categories) after canceling?</a></li>
          <li><a href="#q-sub-device-change">If I change my device during the subscription period, will the subscription carry over?</a></li>
          <li><a href="#q-sub-not-working">I'm subscribed but premium features aren't working. Why?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>🎟 Referral Codes</summary>
        <ul>
          <li><a href="#q-referral-where">Where can I enter a Referral Code?</a></li>
          <li><a href="#q-referral-not-received">I entered a Referral Code but didn't get a ticket.</a></li>
          <li><a href="#q-referral-limit">Can we get tickets every time we refer a friend?</a></li>
          <li><a href="#q-referral-own-code">Where can we find our own Referral Code?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>🏠 Room, Shop &amp; Riamo Points</summary>
        <ul>
          <li><a href="#q-point-earn">How do I earn Riamo Points?</a></li>
          <li><a href="#q-furniture-unlock">How do I get more furniture and items?</a></li>
          <li><a href="#q-furniture-multiple">Can I buy more than one of the same furniture?</a></li>
          <li><a href="#q-room-shared">Does redecorating also change my partner's room?</a></li>
          <li><a href="#q-room-pair-ride">I placed furniture for two, but only one pet gets on it.</a></li>
          <li><a href="#q-furniture-refund">Can I cancel or return furniture I bought?</a></li>
          <li><a href="#q-furniture-request">Will the furniture I requested be added?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>❓ Other</summary>
        <ul>
          <li><a href="#q-skip-question">What if a question feels too hard or I'm just not in the mood?</a></li>
          <li><a href="#q-ads">I saw an unpleasant ad. Can you do something about it?</a></li>
        </ul>
      </details>
    </li>
  </ul>
</div>

<div class="faq-body" markdown="1">

## 🐾 Getting Started {#getting-started}

### How do I get started? {#q-how-to-start}

Here's how to get started:

**For the person sending the invite:**
1. Sign in and tap "Start fresh"
2. Enter your profile and choose your animal
3. Answer the first question
4. Invite your partner
5. After the tutorial, questions will be delivered to both of you at a set time 💌

**For the person who received the invite:**
1. Tap "Start with Invitation Code" and enter the code
2. Enter your profile and choose your animal
3. Answer the first question
4. After the tutorial, questions will be delivered to both of you at a set time 💌

### Can I change my name, gender, or animal's name later? {#q-change-profile}

Yes — all can be changed from "My page" at the bottom of the home screen → gear icon (top right) → "Basic settings" in the Settings section of the Menu. Note: the animal type and color cannot be changed.

### I'm not receiving notifications. How do I fix this? {#q-no-notifications}

Notifications may not be enabled. Please go to your device settings and turn on app notifications for Riamo.

### I'm not receiving questions. What should I do? {#q-no-questions}

Your partner may not have answered yet. The next question is sent at the scheduled delivery time once both of you have answered. Please check whether both of you have submitted your answers.

---

## 📝 Q&A, Couple Quizzes & Answers {#questions}

### How do I see the results? {#q-see-results}

Results are shown once both of you have answered. If you answer first, your partner's answer will be hidden until they respond.

### I answered by mistake. Can I redo it? {#q-edit-answer}

Q&A answers can be edited later. Couple Quiz answers can be edited as long as your partner hasn't answered yet. Once you've both answered, they can no longer be changed, so you can use the comment feature or talk it over in person.

### Can I save my Couple Quiz answers partway through? {#q-quiz-draft}

Yes. Your Couple Quiz answers are saved each time you answer a question, so you can continue later. Go to "Quizzes in progress" in the Couple Quiz list and tap "Resume".

※ Answers in progress are saved only on your device. Please note that they will be lost if you log out, delete your account, reinstall the app, or change devices.

### Can I exchange Riamo Points for Couple Quiz tickets? {#q-quiz-point-exchange}

Yes. On the Couple Quizzes screen, tap your ticket balance and select "Exchange with Riamo Points." The exchange uses the Riamo Points you've earned together, and you share the tickets with your partner.

### Will my partner be notified when I comment on an answer? {#q-comment-notification}

Yes, they'll receive a push notification. A red badge will also appear inside the app.

### My partner received the latest question but I didn't. What should I do? {#q-partner-only-question}

We've confirmed cases where only one partner receives the next question despite both having answered. This may be a bug — please contact us via Menu → Contact Us.

### My past answers and results disappeared. What should I do? {#q-past-answers-missing}

This can happen temporarily due to network congestion. Try reopening the app after some time. If the issue persists after a day, please contact us.

---

## 📷 Album (Monthly Memories) {#memories}

### When can I start adding this month's memory? {#q-memory-when}

You can upload memories for the current month starting from the 1st of each month. Go to "Album" at the bottom of the home screen and tap the + button on "Memories from [month]" to add them. Toward the end of the month, a banner encouraging you to add a memory will appear on the home screen. You can hide this banner by turning off "Monthly Memory Photos" under "Couple Settings" in Basic settings.

### Can I edit a memory I already added? {#q-memory-edit}

You can edit the photos and "Leave a little note." Go to "Album" at the bottom of the home screen → select the memory, and tap the edit icon (pencil) in the top right. Comments cannot be edited.

Photos you added yourself can also be deleted by long-pressing the photo and selecting "Delete this photo" from the menu. Photos added by your partner cannot be deleted.

---

## 📰 Monthly letter {#monthly-letter}

### I didn't receive a Monthly letter. Why? {#q-monthly-letter-not-received}

Your Monthly letter is a record of how the two of you spent the previous month. It may not be published if, for example, you started using Riamo near the end of the previous month.

### My Monthly letter keeps being skipped. Why? {#q-monthly-letter-suspended}

Whether a Monthly letter is published depends on how the two of you used Riamo during the previous month. The more you use Riamo, the more topics your Monthly letter will be packed with, so we hope you'll make the most of Riamo together.

---

## 🛠 Settings & Features {#settings}

### Can I change the question delivery time? {#q-delivery-time}

Either partner can change this. It can be set in 1-hour increments and applies to both partners. Go to "My page" at the bottom of the home screen → gear icon (top right) → "Basic settings" in the Settings section of the Menu → "Question delivery time" under "Couple Settings".

A new question arrives at the set delivery time once both of you have answered.

### How do I log out? {#q-logout}

Go to "My page" at the bottom of the home screen → gear icon (top right) → "Log out" in the Other section of the Menu. After the confirmation screen, the app will return to the startup screen.

### How do I transfer my data to a new device? {#q-transfer-data}

You can transfer your data by logging in with the same account you used on your previous device. If you log in with a different account, it will be treated as a new account, and your previous data will not be carried over.

- If you signed in using Google, please log in with the same Google account on both devices
- If you signed in using Apple, please log in with the same Apple ID on both devices
- If you have linked both Apple and Google, you can sign in with either linked method

If you are switching between iPhone and Android, linking both sign-in methods beforehand lets you sign in with whichever method is easier on your new device.

[Related: Can I sign in to the same account with both Apple and Google?](#q-link-sign-in)

[Reference: If I change my device during the subscription period, will the subscription carry over?](#subscription)

### Can I sign in to the same account with both Apple and Google? {#q-link-sign-in}

Yes. By adding (linking) the other sign-in method (Apple / Google) to your current Riamo account, you can sign in to the same Riamo account with either one. All your data, such as answers, your room, and purchased items, stays the same.

Go to "My page" at the bottom of the home screen → gear icon (top right) → "Manage Account" in the Support section of the Menu → "Sign-in Information", tap "+ Add" next to the method you want to add, and sign in on the Apple / Google screen. When it shows "Linked", you're all set.

※ This is available in the latest version of the app. If you don't see it, please update the app.  
※ You can add it from either iPhone or Android.  
※ Adding a sign-in method does not change your subscription, which stays tied to your App Store / Google Play account. ([What happens to my subscription when I change devices?](#q-sub-device-change))

### Can I unlink a sign-in method I've added? {#q-unlink-sign-in}

We're sorry, but once a sign-in method has been added, it cannot be removed or changed to a different Apple ID / Google account.

Every linked sign-in method can be used to sign in to the same Riamo account, so it's fine to leave a method you don't use as it is.

※ "Delete Riamo Account" does not unlink Apple or Google. It deletes your Riamo account and all of its data, so please do not use it to unlink a sign-in method.

### I see "This account is already used by another Riamo account and can't be added." {#q-link-used-by-another}

This message appears when the Apple ID / Google account you tried to add has already been used to create a different Riamo account. Separate Riamo accounts cannot be merged into one.

Please add a different Apple ID / Google account that hasn't been used with Riamo, or keep using your current sign-in method.

### I signed in after a device change but it's starting from scratch. Why? {#q-fresh-start-screen}

If you sign in with a different account from the one you were using before, the tutorial will start as if you are a new user.

If you sign in with the same account you used previously, the Riamo home screen should appear immediately after signing in. If the home screen does not appear, you may be signed in with a different account. Please try signing in with another account.

If you accidentally started with a new account, please log out or delete the account from the three-dot menu (…) in the upper-right corner of the tutorial screen, confirm which account you should be using, and then sign in again.

### Can I change my cohabitation status? {#q-cohabitation}

Yes, you can change it by following the steps below.

"My page" at the bottom of the home screen → gear icon (top right) → "Basic settings" in the Settings section of the Menu → "Living arrangement" under "Couple Settings"

From the next scheduled delivery time after the change, you will receive questions matching your new cohabitation status.

### Can I set a future date for an anniversary? {#q-future-anniversary}

Sorry, future dates are not supported at this time.

---

## 📅 Anniversaries {#anniversary}

### Some anniversaries can't be deleted or renamed. Why? {#q-fixed-anniversary}

The following four anniversaries are created automatically as default entries and cannot be deleted or renamed: Dating anniversary, your birthday, your partner's birthday, and "The day we started Riamo."

### I want to change the order of my anniversaries. {#q-anniversary-order}

Anniversaries are automatically sorted by the nearest upcoming date and cannot be reordered manually.

---

## 💌 Message Cards {#message-card}

### Can I edit or delete a message card that has already been sent? {#q-card-edit}

You can edit or cancel a sent message card as long as your partner hasn't opened it yet. Open the card and tap "Edit content" to make changes, or "Cancel sending" to cancel it. Once your partner has opened the card, it can no longer be edited or canceled.

Scheduled cards can be edited or deleted before they are delivered (including changing the cover photo).

### My partner and I live far apart. What time zone is used for the message card delivery time? {#q-card-timezone}

The scheduled delivery time is based on the recipient's time zone. For example, if you set it to 8:00, the card will arrive at 8:00 in your partner's local time.

---

## 🚪 Account Deletion & Unpairing {#account}

### How do I delete my account? {#q-delete-account}

In Riamo, you can delete your account directly from within the app:

"My page" at the bottom of the home screen → gear icon (top right) → "Manage Account" in the Support section of the Menu → "Delete Riamo Account"

Please note that once your account is deleted, your data, such as answers and memories, is deleted immediately and cannot be restored, including items you have purchased. Because the data you share as a couple is also deleted, your partner will no longer be able to use Riamo either. Also, subscriptions are not automatically canceled. Please complete the cancellation process separately.

※ Deleting your account does not unlink Apple or Google. Please note that sign-in methods cannot be unlinked.

[Related: How do I cancel my subscription?](#q-sub-cancel)  
[Related: Can I unlink a sign-in method I've added?](#q-unlink-sign-in)

### How do I unpair from my partner? {#q-unpair}

Riamo is designed to be used as a paired service, so we do not provide an option to "unpair" accounts. Instead, we guide users to delete their account.

Related:
- [What happens if my partner deletes their account?](#q-partner-deleted)
- [How do I delete my account?](#q-delete-account)

### What happens if my partner deletes their account? {#q-partner-deleted}

Riamo is designed for use in pairs. After your partner deletes their account, you cannot use the service alone.

When your partner deletes their account, the data you shared as a couple is deleted, and a "Your partner's account has been deleted" screen appears in your app. To start using Riamo with a new partner, tap "Delete and Re-register" to delete your own account, and then sign up again. Please note that if you have a subscription, it is not automatically canceled when you delete your account.

For example, in the case of a couple A and B:
- Person A deletes their account
- A screen appears in B's Riamo app informing them of A's account deletion and requesting B's consent to delete their own account, as the service can no longer be used

---

## 💳 Subscription {#subscription}

### What features are included in the subscription? {#q-sub-features}

The following features are included:

- Ad-free experience
- Monthly tickets to unlock Couple Quiz themes
- Our Wishlist customization (add, edit, delete categories)
- More photos for your monthly memories
- More memories you can register for completed Wishlist items
- Earn double Riamo Points (mission rewards excluded)

Riamo is currently available as a beta version, and we are continuing to review subscription features based on user feedback as we work toward the official release. If there are any features you would like to see, please feel free to share your feedback through the in-app Idea Box.

### Do both partners need a subscription? {#q-sub-both}

No — if either one subscribes, both can enjoy premium features.

### Where can I check my current plan and next renewal date? {#q-sub-contract}

Go to "My page" at the bottom of the home screen and tap "View plan" on the Riamo Plus banner to check your plan, price, next renewal date, and more. If your partner is the one subscribed, the next renewal date will not be shown.

### How do I cancel my subscription? {#q-sub-cancel}

Cancellation is done through Google Play or the App Store, wherever you subscribed. You can also open the store's subscription management screen from "My page" in Riamo → "View plan" → "Manage plan". For details, please check below.

- [Canceling, pausing, or changing a Google Play subscription (Google Play Help Center)](https://support.google.com/googleplay/answer/7018481)
- [How to cancel a subscription on Apple (Apple Support)](https://support.apple.com/en-us/118428)

### Will premium features stop immediately after cancelling? {#q-sub-cancel-timing}

No — even if you cancel mid-term, you can continue using premium features until the next renewal date. Example: For a subscription valid until 7/31, canceling on 7/29 allows use until the 31st.

### Will I lose access to paid features I used (like Couple Quiz answers or added Wishlist categories) after canceling? {#q-sub-after-cancel}

Couple Quizzes you've already unlocked will remain accessible after cancellation, and any tickets you still hold will not expire when you cancel. However, categories added to Our Wishlist during your subscription can no longer be used to filter your list after cancellation. The Wishlist items in those categories will not be deleted and can still be viewed under "All."

### If I change my device during the subscription period, will the subscription carry over? {#q-sub-device-change}

Subscription information is linked to the App Store/Google Play account used at purchase, not your Riamo login account. After changing devices, log in to the App Store / Google Play with the same account used for purchase, then try selecting [Restore Purchase] on the subscription purchase screen.

※ Subscriptions cannot be transferred between different operating systems (Android → iOS / iOS → Android). In that case, please cancel the subscription in the store where you originally purchased it, then purchase it again from the store for your new OS.

- [Cancel on Google Play](https://support.google.com/googleplay/answer/7018481)
- [Cancel on App Store](https://support.apple.com/en-us/118428)

### I'm subscribed but premium features aren't working. Why? {#q-sub-not-working}

Subscription information is linked to the App Store/Google Play account used at purchase, not your Riamo login account. Please verify that the store account is the one subscribed to the service. If you are using the account that subscribed but still cannot access paid features, please contact support via My page → gear icon (top right) → [Contact Us] in the Support section of the Menu.

---

## 🎟 Referral Codes {#referral}

### Where can I enter a Referral Code? {#q-referral-where}

You can enter it on the "Do you have a Referral Code?" screen when you first start the app. If you skipped it, you can still enter it later from "Enter Referral Code" in the Menu within 30 days of pairing.

### I entered a Referral Code but didn't get a ticket. {#q-referral-not-received}

Please check the following:

- Tickets are given when you pair with your partner. Entering the code alone does not give you a ticket
- Codes can only be entered within 30 days of pairing
- The reward can be received only once per couple. If your partner has already entered a code, it will show as received
- You cannot use your own couple's code

### Can we get tickets every time we refer a friend? {#q-referral-limit}

The referring couple can receive tickets for up to 5 referrals per month. The referred friend couple always receives a ticket.

### Where can we find our own Referral Code? {#q-referral-own-code}

You can find it from "Refer a friend" in the Menu. You can also copy the referral message or code and share it with friends from there.

---

## 🏠 Room, Shop & Riamo Points {#fun}

### How do I earn Riamo Points? {#q-point-earn}

You earn Riamo Points by doing the following:

- Both answer a Q&A: +10 pt
- Both complete a couple quiz: +30 pt
- Add the month's memory to the album: +15 pt (once per person)
- Clear Beginner Missions

Riamo Points are shared by the two of you. While subscribed to Riamo Plus, you earn double the points (mission rewards excluded).

### How do I get more furniture and items? {#q-furniture-unlock}

You can use the Riamo Points you've saved to buy any furniture, wallpaper, or flooring you like from the shop. Open the shop from the shop icon at the bottom right of the home screen. You may also receive furniture as a gift from Beginner Missions.

### Can I buy more than one of the same furniture? {#q-furniture-multiple}

You can buy the same furniture more than once. Furniture with color variations can also be bought repeatedly in the same color. Wallpapers and floors can be bought once per color.

※ If your app is not up to date, furniture with color variations can be bought only once per color.

### Does redecorating also change my partner's room? {#q-room-shared}

Yes, your room is shared by the two of you. When either of you saves a new layout, it will be reflected in your partner's room as well. If you both redecorate at the same time, whichever layout is saved last will be applied.

### I placed furniture for two, but only one pet gets on it. {#q-room-pair-ride}

If furniture for two, such as the Double Bed or a Loveseat, is placed right at the left or right edge of the room, two pets riding on it would stick out of the screen. In that case, only one pet gets on and sits in the middle of the furniture. If you'd like both pets to get on, try moving the furniture a little toward the center of the room when you redecorate.

> Whether the pets get on furniture, and which piece they choose, changes each time you launch the app. If there are several pieces of furniture they can get on, they pick only one, so the two pets won't always be on it together.

### Can I cancel or return furniture I bought? {#q-furniture-refund}

Canceling, returning, or reselling purchases is not currently available. Please note that even if you accidentally buy extra copies, the purchase cannot be canceled.

### Will the furniture I requested be added? {#q-furniture-request}

We'll use your requests as a reference when creating new furniture. Please note that we can't reply to each request individually or promise that a requested item will be added.

---

## ❓ Other {#other}

### What if a question feels too hard or I'm just not in the mood? {#q-skip-question}

No worries — you don't have to answer. A casual "let's try again tomorrow" is totally fine! Go at your own pace.

### I saw an unpleasant ad. Can you do something about it? {#q-ads}

We sincerely apologize for any discomfort caused. We have blocking settings in place to prevent ads from inappropriate categories. However, when the advertised app itself is distributed as a security tool or AI tool, for example, we may not always be able to detect in advance if the ad content uses alarming or misleading language. If you encounter a malicious ad, please take a screenshot and contact us through the inquiry form.

Please note that ads and in-app purchases help us maintain stable operations and continue developing new features. We appreciate your understanding.

---

## 📮 Still need help?

Feel free to reach out via Menu → Contact Us.

</div>
