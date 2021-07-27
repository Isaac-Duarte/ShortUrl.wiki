# This is how to use ShortUrl on MacOS!
First download and save the bash script in a safe location! (For Example, your Documents folder)

1. Open a terminal in the desired location.
2. `wget -O SafeUrl.sh https://raw.githubusercontent.com/Isaac-Duarte/ShortUrl/master/url-shortener.bash`
3. `chmod +x SafeUrl.sh`
4. Open Automator and create a 'Quick Action'
![](https://i.imgur.com/9W1jAzn.png)
5. Search and drop into your workflow `Run Shell Script` and type the path to your shell script. ( For Example `/Users/isaac/Documents/ShortUrl.sh`)
![](https://i.imgur.com/0eb69Tf.png)
6. Press Command+S to save and name it `ShortUrl`
![](https://i.imgur.com/PZuKvhK.png)


7. Open System Prefrences
![](https://i.imgur.com/RQ8C037.png)


8. Open Keyboard in the presences menu and select shortcuts
![](https://i.imgur.com/1YWOY21.png)
9. Select Services on the list to the left and then locate ShortUrl. Press `Add Shortcut` and bam you're all good to go!
![](https://i.imgur.com/imLURt3.png)

**From here all you need to do is press that shortcut then a url that is in your clipboard will be converted into a short url**
