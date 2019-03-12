The folders and their contents are complex. Not everyone has the same folders and the information stored is different for users who have a Facebook app stored on an Android phone vs. an iPhone. Here are the folders and what contents are included:

## "about_you"
### face_recognition.json:
Img data of your face.
"Raw data" includes data sets that help Facebook recognize your face.
### friend_peer_group.json:
What life stage you are currently at (ex.starting adult life).
### your_address_books.json
If you connect Facebook with a contact list in your phone, it should show full name and phone number of people in your contact list (from iPhone) + when they are created/updated.
Facebook has an algorithm that extracts possible phone numbers and names. It is possible you might find someone's name who is neither in your Facebook friends or contact list.
## "ads"
### ads_interest.json
Possible add topics you may have an interest in are listed here.
### advertisers_who_uploaded_a_contact_list_with_your_information.json
Businesses who have your contact list are listed here.
### advertisers_you've_interacted_with.json
The ads you have interacted with, specific actions you took, and when you did so are listed here.
## "apps_and_websites"
### apps_and_websites.json
The apps you have installed and websites you interacted with using your Facebook account are listed here.
posts_from_apps_and_websites.json
The posts you made from the other apps and websites to Facebook are listed here.
### "calls_and_messages"
If you are Android user, your call time, when you called, and times you sent text messages are stored here. Facebook can not successfully record those data if you are using iPhone.
The contents of of your phone conversation or text messages are not recorded.
## "comments"
### comments.json
All the comments you made, the description of the comment and to whom you responded to (ex. Yuma replied to someone), when it was posted, and your name are listed here.
## "events"
### event_invitations.json
All the events you were invited to and when they start and end are listed here.
### your_event_responses.json
All the events categorized by if you have joined, declined to go, or had only interest in, are listed here.
### your_events.json
All the events you have created, with its name, coordinate, address, description and timestamp are listed here.
## "files.json"
All the files such as .pdf and .docx (except for images) you have shared in Messenger are listed here.
## "following_and_followers"
### followed_pages.json
Pages you follow are listed here.
### following.json
The people you are following and when you started follow are listed here.
### unfollowed_pages.json
The pages you unfollowed and when you started doing that are listed here.
## "friends"
### friends.json
All your Facebook friends are listed here.
### received_friends_requests.json
All the people you have received a friends request from that are pending are listed here.
### rejected_friend_requests.json
All the people you have rejected a friends request from are listed here.
### removed_friends.json
All the people you have removed from your Facebook friends are listed here.
### sent_friend_requests.json
All the people you have sent friends requests to and did not get accepted from are listed here.
## "groups"
### your_group_membership_activity.json
All the groups you joined and when you joined them are listed here.
### your_groups.json
All the groups you are an administer for are listed here.
### your_posts_and_comments_in_groups.json
All the comments you gave in groups, when and who did it, and the title of that action (ex. "Yuma replied to someone in the group _________") are listed here.
## "likes_and_reactions"
### pages.json
All the pages you liked and when you liked them are listed here.
### posts_and_comments.json
All the reactions you made to other’s posts/comments, their name, and when are listed here.
### likes_on_external_sites.json
All the pages you liked from an embedded Facebook link on an external website and when you liked them are listed here.
## "location"
**[UNVERIFIED]** Possibly all the location information when you used your mobile Facebook app or published your posts on Facebook are listed here.
## "marketplace"
### items_sold.json
All of the items, their prices, category, location, coordinates, description, the specific marketplace name, when it was posted and updated, and who sold them are shown here. Includes items you have posted to sell.
**[UNVERIFIED]** Possibly includes items you have purchased from the Marketplace.
## "messages"
### "archived_threads.json"
Contains repositories including gifs, photos, videos and actual messages you have received/sent and ended up archiving.
### "filtered_threads.json"
Contains repositories just like above, but including the ones filtered.
The reasons why they are filtered is unknown.
### "inbox"
It contains repositories, that is, different groups in Messenger, and each of them contains information about messages you have received and sent.
"Messages" include the autogenerated one like "Say hello to your new friend _____!"
### "message_requests"
The same structure as above, all the messages that you have received but are still pending.
### "stickers_used"
All the stickers used in your messages (received/sent) are listed here.
## "other_activity"
### pokes.json
All the pokes you have sent and received are listed here.
Strangely, it includes a rank.
### polls_you_voted_on.json
Recollection of all the poll you have voted on are listed here.
## "pages"
### your_pages.json
All the Facebook pages you own are listed here.
## "payment_history"
### payment_history.json
Your payment history using Facebook (including ad purchases) are listed here.
## "photos_and_videos"
### "album"
* Contains a series of json files on photos you have uploaded, their comments, and who and when those comments were given.
* the other repos
* Contains actual photos you have uploaded, "thumbnails", "stickers_used" in the comments, "videos" and so on. 
* If you wanted higher resolution files, you will have to redownload your Facebook data file with “Quality of Media” set to HIGH.
## "posts"
### other_people's_posts_to_your_timeline.json
Information about other people's posts to your timeline are listed here.
### your_posts.json
It contains information about every post you have made.
## "profile_information"
### profile_information.json
All information about your previous and current profile are listed here.
### profile_update_history.json
The whole history of changes made on your profile are listed here.
## "saved_items_and_collections"
### saved_items_and_collections.json
This is the activity log focusing on your action of saving files and links.
## "search_history"
### your_search_history.json
All the keywords you have searched in Facebook and when you did so are listed here.
## "security_and_login_information"
### account_activity.json
All the device information including IP address and user agent are stored here everytime you update a session.
### administrative_records.json
Same structure as account_activity.json but regarding administrative action (ex. password change).
### authorized_logins.json
Almost same structure, regarding login (ex. recognized devices).
### login_protection_data.json
The "name" value shows you the approximate GPS location deduced from your IP address, and/or cookie related information.
### logins_and_logouts.json
* When and which IP address logs in and logs out of Facebook are listed here.
* Does not contain a full list.
### used_ip_addresses.json
The list of all the used IP addresses are listed here.
### where_you're_logged_in.json
All the locations where you accessed Facebook, using what kind of device, along with the app you used, agent and IP address, are listed here.
## "stories"
### archived_stories.json
Stories that were archived by the user containing a photo URI, a title, a timestamp and the photo metadata are listed here.

## "your_places"
### places_you've_created.json
All the categories, places, pages or interests you have created for your own sake are listed here.

