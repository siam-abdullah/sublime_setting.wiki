# Sublime Text

## Create command to open Sublime from terminal

### For Mac User
    sudo ln -s /Applications/Sublime\ Text.app/Contents/SharedSupport/bin/subl /usr/local/bin/sub

In terminal use 'sub' command to open sublime.

## User Preferences
This is an example of User Settings for a basic development but please feel free to modify or update as per your choice. I am using following settings.

    {
    "auto_complete_delay": 5,
    "auto_complete_selector": "source, text",
    "create_window_at_startup": false,
	"folder_exclude_patterns":
	[
		".svn",
		".git",
		".DS_Store",
		"__pycache__",
		"*.pyc",
		"*.pyo",
		"*.exe",
		"*.dll",
		"*.obj",
		"*.o",
		"*.a",
		"*.lib",
		"*.so",
		"*.dylib",
		"*.ncb",
		"*.sdf",
		"*.suo",
		"*.pdb",
		"*.idb",
		".DS_Store",
		"*.psd"
	],
    "font_face": "Monaco",
	"font_size": 13,
	"ignored_packages":
	[
        "Markdown",
		"Vintage"
	],
	"open_files_in_new_window": false,
	"rulers":
	[
		80
	],
    "draw_white_space": "all",
	"trailing_spaces_save_after_trim": true,
	"translate_tabs_to_spaces": true,
	"trim_trailing_white_space_on_save": true,
	"word_wrap": true,

    }
