## Welcome to the **Mem.Ory** wiki!

## Description
**Mem.Ory** is a Telegram bot for structured data storing - [@mem_ory_already_taken_why_bot](https://t.me/mem_ory_already_taken_why_bot). <br/>
Its full description and purpose you will find [here](https://github.com/borisPristupa/Mem-Ory#mem-ory).

## Guide
* ### Start the bot
  Just send **/start** command or press **START** button - as you always do when you start communicating with a bot. You'll get some greeting and a help <br/> 
  ![here should have been a screenshot](https://i.ibb.co/VqvwMWb/image.png) <br/>
  Now we are at the **default mode** - when we send any messages, they are saved and an URL is generated for them. <br/>
  **Let's try**
* ### Save data in **default mode**
  ![here should have been a screenshot](https://i.ibb.co/Xy5nQPc/image.png) <br/>
  The bot asks us to add some description for that data, so let's do it <br/>
  ![here should have been a screenshot](https://i.ibb.co/7CN2TWR/image.png) <br/>
  **Now**, we are ready to get out that data
* ### Get the data in **default mode**
  Just send the bot the URL of the data you want to get <br/>
  ![here should have been a screenshot](https://i.ibb.co/GVTbKY9/image.png) <br/>
  <br/>
  **Perfect!** Let's now send some other data <br/>
  ![here should have been a screenshot](https://i.ibb.co/fCDVfpS/image.png)
  ![here should have been a screenshot](https://i.ibb.co/hyctcYM/image.png) <br/>
  Okay, we are ready now to go deeper
* ### Welcome to the **/search mode**
  Let's click the **/search** command on the bottom. Here we go <br/>
  ![here should have been a screenshot](https://i.ibb.co/MkjV6s9/image.png) <br/>
  <br/>
  Now we are in the **/search mode** = an advanced mode of manipulating your data with labels<br/>
  For us, the most interesting thing here is this message: <br/>
  ![here should have been a screenshot](https://i.ibb.co/s5ZwqsN/image.png)<br/>
  **Let's have a more detailed view at it:**
  #### Current label
  On the top of the message we are actually told, that now we see all the data that is marked by 'all data' label and its sublabels - I will call it like we are *"in the 'all data' label"* and "*'all data' is our current label*" <br/>
  #### List of data
  The main part of the message's body is a list of data, that are marked by current label and its sublabels.<br/> 
  Each piece of data is presented here by its URL and the description you've assigned to it. <br/>
  **When created, your data is automatically marked by 'all data' label**<br/>
  #### Sublabels
  Yes, 'contact' and 'media' are actually the direct sublabels of 'all data'.<br/>
  <br/>
* ### Navigate
  Well, now it is time to go further. Click 'media'<br/>
  ![](https://i.ibb.co/HNycK2r/image.png)<br/>
  <br/>
  Okaaay, it looks like it is selected now. But what are we going to do with this selection? Just nothing for now, let's click it again: <br/>
  ![](https://i.ibb.co/kDnTKPM/image.png)<br/>
  <br/>
  Now we see, that we are in the 'media' label, there is no data marked by it and that it has sublabels 'audio', 'photo' and 'video'. As soon as there is no data in here, we understand there is no data under each of those labels. We also have a choice of going back to the 'all data' label, but let's do a trick: scroll up to any URL we've received, and click it<br/>
  ![](https://i.ibb.co/30ntTH9/image.png)<br/>
  <br/>
  - The old navigation message disappeared
  - A new one has been sent to us
  - It now says there is some data marked by 'media'
  <br/>
  Well, that means just what it seems to be: we've just assigned 'media' label to the data, whose URL we've sent. But what if we need that data to be sent to us and not to be assigned to the current label? Here comes the **Configuration** button at the bottom

* ### Configuration
  ![](https://i.ibb.co/WKrvQpb/image.png) <br/>
  <br/>
  There are quite a lot of options, but we need the last message for now. It gives us an ability to give a hint to the bot about how to treat URLs you send to him.<br/>
  - **Send** - the bot will send you the data, whose URL you've sent him
  - **Describe** - the bot will ask you to give a new description of that data
  - **Label** - (default) the bot will mark that data by the current label, or unmark in case it's already marked
  - **Delete** - obviously, the bot will delete that data. Once and forever
* ### Label selection
  Now you will see what 'selecting a label' means. That is pretty simple. But first, let's unmark all the data in the 'media' label and mark it by 'photo'. This is what you should have got<br/>
  ![](https://i.ibb.co/26s3cR5/image.png)<br/>
  <br/>
  Now let's go back to the 'all data' label and click **Send data by selected label(s)** at the bottom:<br/>
  ![](https://i.ibb.co/pQ6H2CH/image.png)<br/>
  <br/>
  Now there are no labels that we've selected. But click the 'media' button to make it selected, and ask the bot to send the data again:<br/>
  ![](https://i.ibb.co/cwCw941/image.png)<br/>
  <br/>
  And that is the data we've assigned to the 'photo' label, not the 'media' one! Awesome, isn't it?<br/>
  **Remember: when you go into a selected label, it is not selected anymore.**
* ### Manipulate labels
  Grab the configurations and select the **goto** option under the second message:<br/>
  ![](https://i.ibb.co/YTGtJDF/image.png)<br/>
  <br/>
  Type *video* and we will navigate to the 'video' label, bypassing the 'media' and tons of clicking on labels for making them selected and so on<br/>
  ![](https://i.ibb.co/1KKXbVK/image.png)<br/>
  <br/>
  Scroll back to the configurations, and now we are interested in the 'sub' button under the second message:<br/>
  ![](https://i.ibb.co/CBZsnB8/image.png)<br/>
  <br/>
  Now send some text, i.e. _this is not magic_<br/>
  ![](https://i.ibb.co/0V9ZCMZ/image.png)<br/>
  <br/>
  Excellent, a new sublabel of 'video' appeared. Change second message's configuration to **super**, and send some another text:<br/>
  ![](https://i.ibb.co/PjB5mC0/image.png)<br/>
  <br/>
  And here is another thing about labels that is different from directories: a label may have several **superlabels**. <br/>
  'some other text' label we've just created is a direct sublabel of 'all data' label. But you may send the name of an existing label, like this:<br/>
  ![](https://i.ibb.co/pL7xyV1/image.png)<br/>
  <br/>
  Well, 'photo' is now a superlabel of 'video'... That makes no sense for me. Let's remove 'photo' from superlabels of 'video' without deleting any of these labels. To achieve that, select the **remove** option under the first configuration message and click on the "Go back to 'photo'": <br/>
  ![](https://i.ibb.co/GVRjgX8/image.png)<br/>
  A miracle or not (I believe it is not), but we've achieved what we wanted. Let's now check that the 'photo' label still exists: **goto** option will help us to do that quickly<br/>
  ![](https://i.ibb.co/9N8tHgV/image.png)<br/>
  <br/>
  **Nice**