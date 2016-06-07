Welcome to the hackerspace wiki!

I know there is a hackerspace wiki here: https://wiki.taipeihack.org/

... but it's a little slow at the moment so I'll write something here temporarily.

Here's a topic discussed on the mailing list:

# [TPEHack Keys] Notifying people about presence (keyholder guidelines)


## 石恩
Mon, Jun 6, 2016 at 10:27 PM (21 hours ago)

Hi all,

張權峰 and I was discussing the keyholder guidelines, and then we thought that concerning yhe last point, considering the large audience of our Facebook fanpage and group, would it be a nice idea if we also our presence there and sticky the post. what do you people think?

張權峰和我討論keyholder準則的最後一條的時候覺得，我們不如也在FB專業和社團發佈消息，讓更大的群眾可以得到即時資訊，你們覺得呢?

(It would be even greater if we can get Greg's login system back online and connected to the website and google group and facebook) 如果Greg的登入系統能恢復並和網站以及google群組和facebook連結那就更好了


## Gergely Imreh
10:39 PM (21 hours ago)
 
Regarding bringing back the checkin system, it needs some work, because our computer setup is now a bit different. Also.... very few people were using the check-in before. Will check it out to revive it anyways.

Facebook: you can try it. I think the always-edited-sticky-post doesn't fit very well with how Facebook works. Creating a facebook page plugin that works with the in-space check-in counter (or rather, the SpaceAPI) would probably be a better way to do it, though not sure how to go about that yet.

There's also some project by Kai and Fabian that I heard about before and is related to this, but not too familiar with it.

Cheers,
   Greg


## 石恩
10:47 PM (21 hours ago)

About bringing the login system back: if it is set up, I think we can try to train  people used to using it.

Ways that i think of include:
1. putting it next to the door
2. provide some strong enough feedback: for example light up a led display and print some message on login and logout.

I'll look into the facebook plugins.
(and see also if there is a way to integrate the google calender with facebook as well )

Cheers,
石恩

## Devry (Tzu-Hsuan) Lin
3:35 PM (4 hours ago)

Hi all,

I would like to help as well. I was the one who moved the computer setup. I like the idea of having the reader closer to the door. In addition, I think removing the need to press the in or out button for the card reading system would be great. If Greg can tell me more about the reader I can make another one if needed and arrange it like those unmanned train station.

Should we get together some times to see how things should be laid out?

## Gergely Imreh
6:59 PM (59 minutes ago)

Hi Devry,

the previous ARM server's SD card has died and took the setup with it. Now the server is a RaspberryPi using FreeBSD (for various reasons, some makes sense, some doesn't), and I couldn't make a number of software work with it that the existing setup needs (in particular Node.js). It's our wiki hosting device, and running a web server. There's also another Linux device that might be better for this role (would work for sure), but the multi-board setup needs some thinking. (sorry if all does not make much sense at the moment).

Regarding telling more about it, the whole project is documented together with hardware and code: https://gergely.imreh.net/blog/2013/07/electronic-check-in-at-the-taipei-hackerspace/ Hope this helps, and of course I can tell more (after re-reading my own blog:)

Also, I think this whole conversation belongs to the general mailing list, not the (quasi-private) keyholder list, so wouldn't mind (actually prefer) to move it to there.

Cheers,
    Greg
