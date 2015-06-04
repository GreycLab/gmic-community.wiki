
### 0-Introduction

This tutorial intends to show how to create a so called user-defined filter in the [G’mic plug-in for Gimp](http://gmic.sourceforge.net/gimp.shtml). It supposes that you don’t know anything in the G’mic command line language.

You can find some quick informations on how to make such a filter close to the beginning of the [default custom command file](http://cimg.cvs.sourceforge.net/viewvc/cimg/CImg/examples/gmic_def.gmic) and directly in the plug-in at <tt>About > Filters</tt> design and here below.

Below, you will be first invited to create a pretty simple filter to understand the basis and then the purpose will be to assemble different filters in order to create a better one.

### 1-My first filter

#### 1.1-The user-defined filter file

All the user-defined filters that you make have to be written in one single text file called *“.gmic”* under linux or MacOS and only *“gmic”* under Windows (there’s a dot at the start of the filename under linux or MacOS, not under Windows). You need to create that file in your home directory if you are under linux or MacOS and in your <tt>Application Data</tt> folder if your are under Windows. For those having difficulties to create a file beginning with a dot under MacOS, use TextEdit.

#### 1.2-The filter appears

To appear in the plug-in, you should include a line starting by <tt>#@gimp</tt> giving your filter’s name, the command name associated with that filter and optionally, a command name to create the preview. Something like that:

    #@gimp My first filter: my_first_filter_command, my_first_filter_command_preview

You can try, put it in your <tt>.gmic</tt> file, refresh the G’mic filter and it should appear at the top of the available filters.

#### 1.3-The filter says something

In the right part of the plug-in window, you can put text and propose different kinds of variables that can be used by the filter command. For that you need again lines beginning by <tt>#@gimp</tt>. As an example, you can paste the lines below in your <tt>.gmic</tt> file and refresh your filter.

    #@gimp My first filter: my_first_filter_command, my_first_filter_command
    #@gimp : note = note("It is my first filter, I am so excited!")
    #@gimp : sep = separator()
    #@gimp : Angle = float(45,0,360)
    #@gimp : Fill the empty space = choice("in black","like the borders","by repeating the image")

#### 1.4-The filter does something

So far, your filter doesn’t work, If you click on apply, an error message will appear. It is because no command is called “my_first_filter_command“, it has to be created using the G’mic command line language. So, our first filter can be completed with 2 more lines to become:

    #@gimp My first filter: my_first_filter_command, my_first_filter_command
    #@gimp : note = note("It is my first filter, I am so excited!")
    #@gimp : sep = separator()
    #@gimp : Angle = float(45,0,360)
    #@gimp : Fill the empty space = choice("in black","like the borders","by repeating the image")
    my_first_filter_command :
      -rotate $1,$2

if you put that in your <tt>.gmic</tt> file and refresh once again the filter, you now have a fully functional filter able to rotate an image. You can adjust the rotation angle from 0 to 360° and the default proposed value is 45. You have 3 choices to “fill the empty space”.

The command used for your filter is called <tt>“my_first_filter_command”</tt> and it is a quite simple command that use the -rotate instruction and the two variables $1 and $2 refer to the 2 ones proposed above: “angle” and “fill the empty space”.

#### 1.5-The filter does what you want

Now you know the basis, you just have to get inspired by the already available filters and [their source code](http://cimg.cvs.sourceforge.net/viewvc/cimg/CImg/examples/gmic_def.gmic) and if you don’t already know it, [learn the G’mic programming language](https://sourceforge.net/p/gmic/wiki/Introduction%20to%20the%20G%27MIC%20command%20line%20tool%20%27gmic%27/). For those of you still reluctant to learn it, by just knowing a few more things, it is possible to assemble already existing filters.

### 2-Assembling filters

After some use of the G’mic plug-in, you might feel that it would be great if some of your favorite filters would be assembled together in order to minimize the number of click. It is somehow possible.

#### 2.1-Mimic a sequential work

If your work is purely sequential, i.e. you apply the first filter on an image, then you apply the second filter on the result etc. then it is relatively easy to create a filter that do both in just one click. For that, you need to get the command lines run in the background of the plug-in and use them to recreate a filter as explained in [the first chapter](https://sourceforge.net/p/gmic/wiki/How%20to%20create%20a%20custom%20filter%20in%20the%20G%E2%80%99mic%20plug-in/#1-my-first-filter).

For example, let’s imagine that you want to assemble B&W pencil followed by Soft glow (both in the Artistic folder). To get the command lines run for those filters, the easiest way is to [run gimp from a terminal and to set the plug-in to verbose](https://sourceforge.net/p/gmic/wiki/The%20command%20line%20behind%20the%20Gimp%20plug-in/). For the 2 filters, you would get in your terminal some interesting lines like:

    [gmic_gimp]./apply/ -v -99 -gimp_pencilbw 0.3,60,0,0,0
    [gmic_gimp]./apply/ -v -99 -gimp_glow 1,0,0

Then your new filter can be written:

    #@gimp BWpencil and Glow: bwpencil_glow, bwpencil_glow
    bwpencil_glow :
      -gimp_pencilbw 0.3,60,0,0,0
      -gimp_glow 1,0,0

And it works the same with 3, 4 and more filters.

#### 2.2-Propose some settings

But you might have noticed (if you tried it), there is no setting proposed in the assembled filter. To add some, you need to do as explained above. Thus if you want to be able to set the size and amplitude for the *B&W pencil* and the amplitude for the *Soft glow*, you would adapt the filter this way:

    #@gimp BWpencil and Glow: bwpencil_glow, bwpencil_glow
    #@gimp : Size = float(0.3,0,5)
    #@gimp : Amplitude for B&W pencil= float(60,0,200)
    #@gimp : Amplitude for Soft glow = float(1,0,20)
    bwpencil_glow :
      -gimp_pencilbw $1,$2,0,0,0
      -gimp_glow $3,0,0

#### 2.3-Complex assembling

Things become more complex when you have to deal with several images during the filter sequence that you want to assemble. It happens if you keep the original by setting the Output mode to New layer (or New whatever) or if one of your original filters creates several images (as <tt>Layers > Tiles to layers</tt> or <tt>Layers > Split tones</tt>). You can master that by just learning 2 easy more things from the G’mic language.

##### 2.3.1-Keeping the original

So far, to call a G’mic command, you write a dash (-) followed by the command name, for example:

    -gimp_pencilbw 0.3,60,0,0,0

Well, if you put 2 dashes instead, G’mic processes the image the same way, but it also keeps the original. If you try the filter below, even if you set the Output mode to In place, you get your result in a new layer:

    #@gimp Keep BWpencil : keep_bwpencil, keep_bwpencil
    keep_bwpencil :
      --gimp_pencilbw 0.3,60,0,0,0

##### 2.3.2-Dealing with several images

When it deals with multiple images, G’mic gives them numbers starting from 0. So in the previous example, your original image would be the number 0 and the <tt>B&W pencil</tt> processed one would be the number 1.

If you don’t specify anything, by default, the next command apply to every images. For instance, in the next filter, <tt>Soft glow</tt> is applied to the original and to the <tt>B&W pencil</tt> processed ones.

    #@gimp Keep BWpencil plus glow : keep_bwpencil_glow, keep_bwpencil_glow
    keep_bwpencil_glow :
      --gimp_pencilbw 0.3,60,0,0,0
      -gimp_glow 1,0,0

But, if you paste the image number into square brackets to your command name, then the process will apply only to the specified image. Thus, if you modify the previous filter as below, the glow is only performed on the B&W pencil processed image, leaving the original untouched:

    #@gimp Keep BWpencil plus glow : keep_bwpencil_glow, keep_bwpencil_glow
    keep_bwpencil_glow :
      --gimp_pencilbw 0.3,60,0,0,0
      -gimp_glow[1] 1,0,0

You can ask to specifically process several images by adding numbers separated by a comma. To process the first, the third and the fifth one, you would paste [0,2,4] to the command name. There is [more](https://sourceforge.net/p/gmic/wiki/Introduction%20to%20the%20G%27MIC%20command%20line%20tool%20%27gmic%27/#52-restricting-an-instruction-to-only-some-images) you might want to know about [that](https://sourceforge.net/p/gmic/wiki/About%20the%20image%20stack/).

##### 2.3.3-Let’s finish that

This last filter seems so far unfinished to me, I feel that it could be useful to someone if the two layers obtained were composed together with some kind of <tt>Layers Multiply</tt> and if some tweaking possibilities was offered to the user. And since 2 filters were built during this tutorial, let’s place them both in the <tt>.gmic</tt> file, so that both can be used in the plug-in. The whole thing becomes then something like:

    #@gimp My first filter: my_first_filter_command, my_first_filter_command
    #@gimp : note = note("It is my first filter, I am so excited!")
    #@gimp : sep = separator()
    #@gimp : Angle = float(45,0,360)
    #@gimp : Fill the empty space = choice("in black","like the borders","by repeating the image")
    my_first_filter_command :
      -rotate $1,$2

    #@gimp Filter tutorial : filter_tuto, filter_tuto
    #@gimp : Size = float(0.3,0,5)
    #@gimp : Amplitude for B&W pencil= float(60,0,200)
    #@gimp : Amplitude for Soft glow = float(1,0,20)
    filter_tuto :
      --gimp_pencilbw $1,$2,0,0,0
      -gimp_glow[1] $3,0,0
      -blend multiply

#### 2.4-Further

Since this is programming, you are ought to meet some bugs. To debug, think about running gimp from the terminal and set the Output messages to Verbose or Very verbose. And don’t stay stuck alone, [get inspired, get help and share what you’ve made](http://www.flickr.com/groups/gmic/).
Once you’ll have played a bit, you might want to [learn a few more tricks for your filters](https://sourceforge.net/p/gmic/wiki/Making%20better%20custom%20filters/).
