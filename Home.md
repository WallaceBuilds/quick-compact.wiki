Welcome to the quick-compact wiki!

### Initial Purpose of QuickCompact
I originally built QuickCompact for work. We needed to take many photos of rooms using our phone, and these image files were often many megabytes in size. Due to storage limitations, we desired to compress the images in a manner that would take many images and apply the same compression method to each image file. I desired to create a tool that was straight-forward and easy to use. I also wanted to pair a graphical interface with the PIL/Pillow libraries of Python. In the process, I was able to get a better understanding of building tools in Python as well as make a project that I could expand upon and use whenever I needed.

### Outlook for Future Development
With the current build (0.9.1) the QuickCompact script does everything that I originally intended the script to do. However, I am not satisfied with completing the script as a simple tool. I would like to make QuickCompact a highly customizable image compression tool. I will be following a loosely-projected roadmap to further develop the tool and keep track of short and long-term goals.

1. Implementing a wide variety of Pillow tools into an Advanced tab of the script
     * This will be found in a new .py file that accompanies the current script, rather than expanding upon the original script. This allows one to separate the scripts without losing the original functionality of the original script.
     * I would like to add functions such as color-alteration and watermarking while doing so in batches. This could make the script much more useful for companies and web developers looking for a lightweight tool that takes care of most of the functions they need when manipulating images.
2. Migrating the QuickCompact script into a true object-oriented language, such as Java or C#
     * This not only allows me to increase my understanding of another language and, as a personal growth milestone, it will allow me to start focusing on building my own compression algorithms rather than relying on the Pillow package. 
