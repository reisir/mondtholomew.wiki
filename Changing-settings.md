How to access and modify the Mondtholomew variables file.

# Accessing the variables file

To access the variables file, right click any Mondtholomew skin and choose "Edit variables"

![image](https://user-images.githubusercontent.com/93496808/230788390-9729ddab-c39d-4af0-a574-8a929d6eee15.png)

# Changing the variables

The variables file is just a text file. You can type or copy paste in new values for most of the options inside it.

For example, to change the colors of Mondtholomew, find the `MainColor` and `AccentColor` variables in the file. They are under the SETTINGS header, before the CLOCK header.

## Changing Mondtholomew to a dark - pink theme

Change the two colors from

```ini
MainColor=255,255,255
AccentColor=250,126,0
```

to:

```ini
MainColor=25,25,25
AccentColor=250,126,255
```

# Applying the changes

Once you're done with changing the values, save the file (`ctrl + S`) and refresh Mondtholomew. This loads the new variables to all of the Mondtholomew skins.

![image](https://user-images.githubusercontent.com/93496808/230788546-08b0efb3-7ff2-4664-950c-172f72d378d4.png)

# Common changes

See [common variables](https://github.com/reisir/mondtholomew/wiki/Common-variables) for commonly made changes and examples.


