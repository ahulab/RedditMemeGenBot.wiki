Welcome to the RedditMemeGenBot wiki!

### Things that work
* Currently the script will get the top 25 posts from the hot page of /r/pics and then get the top comment from each and paste the text onto the picture submission 
* Top and bottom text always stay within bounds of image

### Things that kind of work (read: bugs)
* Depending on the length of the text, the image is sometimes overloaded with overlapping text

### Things that do not work (yet)
* Currently we're only grabbing posts that have a URL with jpg
* We should also be getting non jpg image file-types in the future
* Imgur albums are being ignored
* In the future I'd like to just grab the first image from the album and use that to paste text into

### Planned Enhancements
* Eventually I'd like this to be entirely hands off. I plan on setting up a cron job to run the bot once a day and meme-ify the top 25 posts of the day from /r/pics. It should then upload all of the collected images to an imgur album with the current date as the name. Each picture will include as a comment:
* a link to the post
* the author of the post
* the author of the comment


