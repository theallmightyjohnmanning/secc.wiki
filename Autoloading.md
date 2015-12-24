### Summary
SECC uses the [psr-4](https://www.reddit.com/r/PHP/comments/1kvr1f/the_new_autoloading_standard_psr4_passes_entrance) auto loading standard. To make things simple, it's using the composer auto loading file. In the `composer.json` file you will see the following object...  
```json
    "autoload": {

		"psr-4": {

			"SECC\\": "app/"
		}
	},  
```
Don't modify this line, but you may add to it if you wish. For example, you want to have your own namespace, you would add to the object like this .....

```json
     "autoload": {

		"psr-4": {

			"SECC\\": "app/",
                        "MyNameSpace\\": "your-namespace-directory"
		}
	},  
```
You would then need to dump the auto load file. Use the composer command `composer dump-autoload -o`. This will generate a namespace auto loading system in your own directory outside of the app folder. This however is not necessary if you do not intend to use your code outside of the SECC framework. You may simply extend SECC by adding services to it's container.  

Click [here](https://getcomposer.org/doc/04-schema.md#autoload) for official composer psr-4 auto loading documentation.  

The entire application is under the SECC namespace so the structure would subsequently result with namespace path's beneath the app directory being appended onto SECC. The commands namespace is also the commands folder, so every class within the `app/commands` directory is under the namespace `SECC\Commands`, and the file name is the same as the class name. 