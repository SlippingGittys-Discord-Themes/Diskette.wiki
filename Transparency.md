**Transparency** support with Diskette can be a bit of effort & have quite a bit of caveats. I feel it's important for me to show you the *cons* of this feature before jumping right in.

One of the defining aesthetics of this theme is the little fancy headers that accompany almost every window.

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/7e38825a-68cb-4079-8dfa-0971259783f1)
![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/b14d0280-2544-4ff3-a7ac-226d7fe2e8dc)
![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/ae0e3946-97fb-4fd8-9932-48feba82468a)

We can achieve this look rather easily. 

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/83f58c46-f4e6-4ca0-98f5-66264194c076)

This inserts a block of text into the defined element, and adds a background to it with a variable that is the same color as the theme's background. This gives the **illusion of the border being interrupted.**

### So with all of this in mind, using the text headers is impossible with the way I have things set up. They need to be disabled if you want to use transparency. 

# How to use transparency with Diskette

There are many different use cases I have to accommodate for, and many different operating systems I have to keep in mind.

I personally use Windows (11), I do not own a Mac and I do not use any Linux distributions. Feel free to contribute to this article if you would like to help in those areas.

From here on out, this is what I can personally advise with.

## From your Discord client mod of choice, open your Diskette.theme.css file in your text editor of choice.

We are going to navigate to these two lines here. **Color Schemes** & **Fancy Window Title Headers**.

- **Color Schemes:** Rename that last word (before .css) to "**Trans"**.
- **Fancy Window Title Headers:** Break the URL, or remove it entirely.

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/b569df19-ec8d-4d65-8fcd-4f57cea5f955)

### The rest entirely depends on how you use Discord.

I'm using Vencord, so I'm going to show you how to do this on **Vencord** and **Vesktop**.

## ![vencord sorry for stealing luckfire](https://discord-extensions.github.io/assets/icons/vencord.gif) **[Vencord](https://github.com/Vendicated/Vencord)**

Go to **__User Settings__ > Vencord > Vencord > Enable window transparency**. Enable this.

- After enabling, *completely* restart the Discord client.

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/53d9d57f-5b40-4ade-9a0a-3726a18e07d0)

HOLY SHIT HATSUNE MIKU HOW DID YOU GET TH-- oh that's just my wallpaper, oops.

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/2d5a63bd-00ef-4fba-9038-381a0d0e5a55)

# BUT VOZYYYYY, HOW DO I MAKE IT ALL LIKE, GLASSY? FROSTED GLASS. I NEED THAT FROSTED GLASS. GIMMMEEE...

Yeah aight this is actually a lot easier than you thought. It's gonna involve installing another program though, so if you're 14 years old and still using the family computer, I'm sorry bestie </3.

### Install MicaForEveryone

[MicaForEveryone](https://github.com/MicaForEveryone/MicaForEveryone) is a program that allows you to customize the translucency background effects on a "Global" or "Process-by-Process" basis. It's completely open source (MIT) and free to install.

Once you have that program installed, open it up, and navigate to the bottom left sidebar. 

Press the "+" button, then "Add Process Rule", and type _**"Discord"**_.

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/482bf832-a3b6-4f3c-bc2b-bd9b3bd3428a)

With your newly added "Discord" tab on the sidebar, open this tab, and then choose a Backdrop Type. We're going to be using **Acrylic**. Feel free to try others, I haven't.

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/685d3dc9-9594-4c30-88b2-cb335f909895)

After **Restarting your Discord client**, you should no longer see Hatsune Miku, if Hatsune Miku is your wallpaper, I mean.

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/42a2681a-6a91-490d-98ac-adf8d59a9c71)

## ![vesktop booooys. ugh... boyssss](https://discord-extensions.github.io/assets/icons/vencord.gif) **[Vesktop](https://github.com/Vencord/Vesktop)**

You should not need **MicaForEveryone** for Translucency on Vesktop.

Go to **__User Settings__ > Vencord > Vesktop Settings > Transparency Options > Enable window transparency**. Enable one of these. Again, I'm using **Acrylic**. Feel try the other options.

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/78ccae86-6be7-4f6b-9ee3-18bf84ec345d)

After **Relaunching Vesktop**, Hatsune Miku should show up. Forever. RAWR.

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/2be9a971-fc36-4ec1-b6e4-07a3fa37759d)

## I'll write about BetterDiscord later lmao