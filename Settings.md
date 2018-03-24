# Light Groups
[![Setting up Light Groups](https://i.imgur.com/zBTnlvo.gif)](https://i.imgur.com/zBTnlvo.gif)

# Other settings
[![Other Configurations](https://i.imgur.com/1tZhC9G.gif)](https://i.imgur.com/1tZhC9G.gif)

# Explanation
* Threshold
  * This is used to ignore the lower brightness values and saturation values when calculating most used colors from the picture frame.
* Color bias
  * Think of it as the opposite of `color variation`
  * Higher the value => higher the accuracy of colors => lower color variation
    * If the picture frame had 3 shades of red, green and blue, for example, it will return 9 different colors to be set for your lights in the sorted order, so if you had 3 lights, it might use the three shades of red to set colors for these three lights => lower color variation
  * Lower the value => lower the accuracy and more grouping of colors => => lower color variation
    * Different shades of each primary color will be grouped together and 3 primary colors will be returned in sorted order to be set for your lights, so if you had 3 lights, it will use all three colors for these lights => higher color variation