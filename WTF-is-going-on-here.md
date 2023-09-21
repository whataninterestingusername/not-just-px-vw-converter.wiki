# PX-VW converter with object generation

***

## Why it even exists
For TailwindCSS config, to avoid tons of arbitrary values if my project requires usage of VW units.

## How it works
### Getting values
To get VW off PX and target viewport: `( {{value in PX}} / {{target viewport value in PX}} ) * 100`
To get PX off VW and target viewport: `( {{value in VW}} * {{target viewport value in PX}} ) / 100`

### Getting the entire list
Just your regular `for` loop.
```
for(let i = 0; i < {{target viewport}} + 1; i++){
    object[ {{prefix}} + i + {{postfix}} ] = ((i / {{target viewport}} ) * 100).toFixed(3) + "vw";
}
```
### Getting ranged list
After Vue gets something to work with, it filters received string into two arrays named Single and Double, using comma as delimiter and splits based on it.
Single is an array of singular values, Double is two-dimensional array for ranges.
In this particular case, to get ourselves a range, we use dash to indicate that these two random numbers is a range and should be treated as one, dash is used as a delimiter for range numbers.
Though as of now (2023-09-22) user may input something like `42-----1---23` (edit, same day: it is now restricted, though user still can input `43-94-54`, for example), I decided to counter that with some filtering and sorting.
Any empty value between dashes is removed (though it's not needed anymore), and numbers are sorted. Even if the amount of numbers is > 2, because the array is sorted, Vue get the min and the max, using indeces of 0 and -1 (the first element and the last element), so any numbers in between are just ignored.

Fun side-effect of using an object for this is that any repeated value (like if user inputs something like `5, 42, 4-43`) won't get in the list because same keys are not allowed. I probably should've filter this on my own, but if it works - it works.

### Input processing
Just some cursed Regex.
* `/(\d)\s/g` - To replace space after a digit to a comma, to enhance user experience;
* `/(\s)\s/g` - To restrict extra spaces after a space;
* `/(\-)[\s\-]/g` - To restrict extra dashes after a dash;
* `/[^0-9,\s\-]/g` - Things allowed to input at all;
These are used to replace anything we don't want and keep it in check, to avoid extra processing and errors.

That's pretty much it. 
It was fun building it.
Hope it helps.