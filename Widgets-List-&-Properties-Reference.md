## Information about Properties

Every widget has properties, with settings such as where to receive information, update frequency, and customization options. By default, every topic has 2 properties, `topic` (String), and `period` (double).

# Widgets List

## Text Display

![image](https://github.com/Gold872/elastic-dashboard/assets/91761103/50be6ee9-519c-4ae8-84d0-12576206f579)

## Number Slider

![image](https://github.com/Gold872/elastic-dashboard/assets/91761103/ef3439e7-f0a4-45b8-b560-28aebcd69cdf)

### Properties
- `min_value` - The minimum value of the number slider (Defaults to -1.0)
    - Decimal number
- `max_value` - The maximum value of the number slider (defaults to 1.0)
    - Decimal number
- `divisions` - The number of divisions between the minimum and maximum (defaults to 5)
    - Positive whole number

## Graph

![image](https://github.com/Gold872/elastic-dashboard/assets/91761103/32cceab7-2553-44df-9485-82ebca738a46)

### Properties
- `time_displayed` - The amount of time (in seconds) to display the latest data (defaults to 5.0)
    - Decimal number
- `min_value` - The minimum Y value of the graph (defaults to nothing)
    - Decimal number
    - If no value is provided, the graph will dynamically change the minimum Y value depending on the data the graph is displaying
- `max_value` - The maximum Y value of the graph (defaults to nothing)
    - Decimal number
    - If no value is provided, the graph will dynamically change the minimum Y value depending on the data the graph is displaying
- `color` - The color of the line (defaults to light blue)
    - 32 bit int (format: 0xAARRGGBB)

#### 32 Bit int information
- The value starts with 0x, and then the ARGB code
- To obtain the ARGB code, use this [Color Converter](https://www.myfixguide.com/color-converter/)

## Boolean Box

![image](https://github.com/Gold872/elastic-dashboard/assets/91761103/761f7dc1-506b-4aed-8447-ac602ca6098b)

### Properties
- `true_color` - the Color to display when the value is "true" (defaults to green)
    - 32 bit int (format: 0xAARRGGBB)
- `false_color` - the color to display when the value is "false" (defaults to red)
    - 32 bit int (format: 0xAARRGGBB)

#### 32 Bit int information
- The value starts with 0x, and then the ARGB code
- To obtain the ARGB code, use this [Color Converter](https://www.myfixguide.com/color-converter/)