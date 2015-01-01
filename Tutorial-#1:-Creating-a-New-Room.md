Since Inuvik is an adventure game engine, you definitely want to create a new room. In the base engine, you should already have 2 rooms for you to look at. You should first play through the game before moving with this tutorial. (Don't worry, the game is very short and will take you less than 5 minutes to complete it.) After you have played the game, we will go through Sally's room code to see what is going on. (Sally's room class can be found in ./lib/room/second.rm.) If you are stuck on certain part, you should also consult Gosu documentation as well. Here is her room's entire code:

    require 'gosu'
    require './lib/scene'
    require './lib/resource'
    require './lib/dialog'

    class SecondRoom < Room

        def initialize
            super

            # Pre-Entrance Dialog definition
		
            d = DialogBranch.new
            d.alert("Welcome to Sally's room!")
            d.start
		
            # Play a new song
            #$window.cur_song = Gosu::Song.new($window, "./res/song/___")
            #$window.cur_song.play(true)
		
            # Set up the background
            @background = Gosu::Image.new($window, "./res/img/orangeroom.png", true)
		
            # Load temporary resource.
            @girl1_image = Gosu::Image.new($window, "./res/img/girl1.png", true)
		
           # Adding events.
           add_event(:right, 720, 280, Resource.loaded_images[:rightnav], lambda {
               require './lib/rooms/first'
               goto(FirstRoom)
           })
			
           add_event(:girl, 500, 250, @girl1_image, lambda {
               d = DialogBranch.new
               if not Resource.temp_vars.key?(:guy_spoken)
                   d.speak("Sally: Hi! My name is Sally. I am Max's more mature sister.")
                   d.play_song("./res/song/boss.ogg")
                   d.speak("Sally: My scatterbrained brother should be somewhere else right now, but he forgets.")
                   d.speak("Sally: Could you remind him?")
                   d.alert("Uh oh! You should remind Max!")
                   d.stop_song
               else
                   d.speak("Sally: I see. My brother's gone. Thanks for reminding him.")
               end
               d.start
           })
        end
    end

Note that Sally's room is a singleton class and it inherits from Room. If you want to create your own room, you will to create a similar class. This tutorial will let you get started on creating your own room.

We will analyze the code part by part. Here is the first part:

    d = DialogBranch.new
    d.alert("Welcome to Sally's room!")
    d.start

What it does is creating a new Dialog that will display one alert. Afterwards, it kicks the dialog into action. This is why when you first enter Sally's room, you see this welcoming dialog. If you think that the player is not that bright and requires repetition, you may replace the above code with this:

    d = DialogBranch.new
    100.times do
        d.alert("Welcome to Sally's room!")
    end
    d.start

You're welcome!

If you are astute, you may notice that Dialog class is missing. It simply doesn't exist in the game. The plot twist is that Dialog is actually an abstract data structure whose nodes are DialogBranch. For the Dialog shown above, it has only one branch. However, you can connect other branches as well by setting the DialogBranch.set_next_branch.

    d.set_next_branch(lambda { 
        if Resources.temp_vars.key?(:master_sword_obtained)
            e
        else
            f
        end
    })

So when a DialogBranch ends, it will execute a function that would lead to a new DialogBranch. 

DialogBranch has the following function for you to make a Dialog:

- background(image): Change the background to Gosu::Image specified in image, or if the argument is actually a file path string, load the image and change the background to it.
- text_input(var_name, is_temp, question): Ask the player for a text input and store it in either Resource.temp_vars or Resource.save_vars based on whether is_temp is true or not. question is an accompanying text for the input. Resource.save_vars is useless for now since I/O still hasn't been implemented.
- decision(var_name, is_temp, answer_array): Ask the player to select a predetermined choice and store it in either Resource.temp_vars or Resource.save_vars based on whether is_temp is true or not. Resource.save_vars is useless for now since I/O still hasn't been implemented. answer_array is a String array filled the choices. Note that when a selection is made, it is the index number that is stored, not the answer_array's elements.
- alert(text): Show text onto the screen.
- speak(text): Identical to alert(text) except that the text is displayed in a different style.
- play_song(song_path): Play a song by streaming the song found in song_path.
- stop_song: Stop the current playing song.
- func(func): Execute an arbitrary function. Use this to keep a piece of code from executing a certain part of the Dialog is completed.

With Dialog 101 out of the way, now let's analyze this part:

     # Play a new song
     #$window.cur_song = Gosu::Song.new($window, "./res/song/___")
     #$window.cur_song.play(true)

This part should be obvious enough. You play song and loops it indefinitely. The code is dummied out because there is no good song to play. However, if you do have some awesome song (like Justin Bieber's Baby or Rebecca Black's Friday) to play, by all mean, change the code. I have tested it before and it works.

It's important to note that the song will not stop when you get into the next scene/room. It's your responsibility to stop the song by yourself. Read Gosu's documentation on more how you can manipulate a song.

Next, we are going to look into changing background of the room and temporary resource management - that is, how we are going to deal with resources that are not going to be reused a lot. The code is right next to the music code:

    # Set up the background
    @background = Gosu::Image.new($window, "./res/img/orangeroom.png", true)
		
    # Load temporary resource.
    @girl1_image = Gosu::Image.new($window, "./res/img/girl1.png", true)

A Room always have @background variable. Change it to any Gosu::Image you like, or leave it nil if you like total darkness. For variable @girl1_image, we are simply creating a temporary Gosu::Image variable that will removed from the memory once we are done with Sally's Room. This tactic is good when you are not going to frequently reuse the image object. If you want something that persists, you should consult Tutorial #2.

Finally, we are going to deal with Event. An Event is a button on the screen. Once clicked, it will interact with the player. In Sally's room, we have two event. Here is the code for one of the events:

    add_event(:right, 720, 280, Resource.loaded_images[:rightnav], lambda {
               require './lib/rooms/first'
               goto(FirstRoom)
           })

We can add an event by simply calling add_event function inside the initializer. add_event takes four arguments: name, x-position, y-position, image and function that would be triggered when the player clicks on it. Note that for image, we use Resource.loaded_images[:rightnav]. This means we are using a persisting image. Read Tutorial #2 to learn more.

In the lambda, you will see the line goto(FirstRoom). This obviously means going back to the first room. This function takes class name as an argument. goto is not the only room manipulation function here though. You also have a function called refresh which will reload the room. refresh is used when certain changes have been into the room. Note though that since Inuvik is supressing other part of the game until the Dialog is finished, you won't see refresh in action until the Dialog is done.

OK, this tutorial should tell you how to use Inuvik, so let's get started!