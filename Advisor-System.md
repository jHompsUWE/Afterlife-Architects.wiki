### The advisor system is broken down into three parts:
 * The dialogue generation and displaying
 * The accessibility of certain dialogue labelled as 'Faults'
 * The animation whilst displaying dialogue

### Dialogue System

For dialogue to be shown to the player a system needs to be in place to control: what string is in a dialogue box, which of the advisors are speaking and what the next dialogue will be after the current one has ended.

These three requirements can be constructed with three arrays. A simple string array that holds text for the dialogue of their associated index. An enum array to dictate which advisor is speaking for that index. And another array holding ints, directing what index is next after the current index, ending the dialogue requires pointing to '-1' as it is not a valid index. 
E.g.
    
    string dia_array_string[3] = { "Starting dialogue box!","Continuing dialogue box!","Ending dialogue box!" };
    int dia_array_pointers[3] = { 1,2,-1};
    Advisor dia_array_advisor[3] = { Jasper,Aria,Aria };

This example has three dialogue parts which point to the next one until it reaches the end and points to -1.

To utilise these variables with the dialogue there are two functions:

GenerateAdvise:

    void AdvisorManager::GenerateAdvise(int index)
    {
        dia_time_tracker = 0;
        dia_current_index = index;
        advisor_window->set_text(dia_array_string[index]);
        dia_string_length = dia_array_string[index].length();
        dia_state = Talking;
    }

This starts the advise of a certain dialogue in the array and sets other private variables used within the function below.

Update:

    void AdvisorManager::Update(GameData* game_data)
    {
        if (dia_state == Talking)
        {
            if (dia_time_tracker >= dia_time_scale * dia_string_length)
            {
                // If dialogue should end after timer
                if (dia_array_pointers[dia_current_index] != -1)
                {
                    // If there is more dialogue to be displayed
                    GenerateAdvise(dia_array_pointers[dia_current_index]);
                }
                else
                {
                    // If not more dialogue is after
                    dia_state = Finished;
                    // Clear textbox
                    advisor_window->set_text("");
                }
            }
            else
            {
                // If dialogue is still going
                dia_time_tracker += game_data->delta_time;
            }
        }
    }

### Fault System

Dialogue needs to be locked under certain conditions otherwise every possible dialogue is offered to the user, which goes against the theme of the advisors. This lock can be acheived by adding or removing something called 'Faults'. Faults act as a stack of integers which point to multiple variables dictating how the fault opperates. Faults are broken down into: the start of the dialogue, the title of this sequence of dialogues, and which of the advisors are going to talk. Only 5 faults can be stored at a time as there are only 5 option buttons in the UI window.

When a fault is added or removed then the UI needs to update which is done by sending what all 5 current faults are / aren't.

    void AdvisorManager::AddFault(int index)
    {
        // Checks if fault is already shown
        bool contains_fault = false;
        int last_point = -1;
        for (int i = 0; i < 5; i++)
        {
            if (current_faults[i] == index)
            {
                contains_fault = true;
            }
            if (current_faults[i] != -1)
            {
                last_point = i;
            }
        }

        // If fault is not already shown and there is space to show this fault
        if (!contains_fault && current_faults[4] == -1)
        {
            current_faults[last_point + 1] = index;
            UpdateButtons();
        }
    }

    void AdvisorManager::RemoveFault(int index)
    {
        // Checks if fault is already shown
        bool contains_fault = false;
        int fault_point = 0;
        for (int i = 0; i < 5; i++)
        {
            if (current_faults[i] == index)
            {
                contains_fault = true;
                fault_point = i;
            }
        }

        // If fault is not already shown and there is space to show this fault
        if (contains_fault)
        {
            for (int j = fault_point; j < 4; j++)
            {
                current_faults[j] = current_faults[j + 1];
            }
            current_faults[4] = -1;
            UpdateButtons();
        }
    }

    void AdvisorManager::UpdateButtons()
    {
        for (int i = 0; i < 5; i++)
        {
            if (current_faults[i] != -1)
            {
                advisor_window->set_option_box(i, dialogue_standpoints[current_faults[i]], dialogue_titles[current_faults[i]]);
            }
            else
            {
                advisor_window->set_option_box(i, Neither, "");
            }
        }
    }

### Animation System

The animation is split into the talking sprites and idle sprites.

### Idle

The idle animations consist of both Aria and Jasper blinking at random intervals and having their own idle animations. Aria sticks their tongue out and Jasper flaps their wings.

![diagram_2](https://user-images.githubusercontent.com/95930453/224548903-06c9f082-72da-48cd-a4d8-6711b9e8c91e.png)
Both the idle animation and blinking animation are seperated between a timer that randomises between two floats to give a natural feel between them. The blinking animation takes priority over the idle animation if the are active at the same time, as shown in the diagram above.

### Talking

Advisors have their talking animations based on what they are saying in the dialogue, this can be achieved by tracking how much time has passed and how long the dialogue will take to find out where they are in the dialogue.

![diagram_1](https://user-images.githubusercontent.com/95930453/224548895-e9ce480b-f734-402b-87f2-7e08080680c6.png)

    int AdvisorManager::GetCharIndex()
    {
        int int_temp = (int)(dia_time_tracker / dia_time_scale);
        char char_temp = dia_array_string[dia_current_index][int_temp];
        // If invalid (space, commas, etc.) return -1 for idle sprite
        if (char_temp == ' ')
        {
            return -1;
        }
        char_temp = toupper(char_temp);
        int_temp = (int)char_temp - 65;
        return int_temp;
    }

The function above accomplishes this task and returns the ASCII value of the character which will be used later to dictate what sprite is shown in the UI.

The talking animation utilises parallel arrays to point which letter in the alphabet does which sprite. An easy way of understanding it is the diagram below.

![diagram_3](https://user-images.githubusercontent.com/95930453/224548912-80716990-908c-4751-a8be-b580886a5f01.png)

There is an array [Row 2] that is of size 26 where each index matches a letter in the alphabet [Row 1]. This array holds integer values that point to another array of image filenames [Row 3]. So whenever the script needs to find the corrosponding image of a letter then all that needs to be done is call image_array[array_pointers[character_index]] also shown as Row3[Row2[character_index]] to get that image name. The character index is obtained through the function above called GetCharIndex().

With this system in place the sprite can be easily produce in a few lines.

    int index = GetCharIndex();
    if (index < 0)
    {
        advisor_window->set_aria_image("ArIdle1");
    }
    else
    {
        advisor_window->set_aria_image(aria_images[aria_img_pointers[index]]);
    }

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects/wiki)

***
Worked on by Oscar Wilkinson