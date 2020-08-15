### My token is disappearing too quickly, I can't copy it!
**1.** Open the developer tools by pressing **Ctrl+Shift+I** (⌘⌥I on a Mac) on Discord<br>
**2.** Go to the **Network** tab<br>
**3.** Search for `messages?limit=50` and click it<br>
**4.** On the right, make sure the Headers tab is selected<br>
**5.** Scroll down to the Request Headers section and look for the `authorization` code<br>
Too complicated? [This image might help you](https://user-images.githubusercontent.com/21324788/44003408-13eb2088-9e07-11e8-9c3c-016d9876bbea.png).<br><br>
If you can't find the `messages?limit=50`, try switching channels or reload Discord with Ctrl+R (⌘R on a Mac).<br>