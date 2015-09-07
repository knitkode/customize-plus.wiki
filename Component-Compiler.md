![Customize Plus Docs](https://raw.githubusercontent.com/PlusWP/roots/master/design/customize-plus/customize-plus--docs--header_small.png)

*This component does nothing without a theme that supports it and implement it.*

This component allows theme developers to write a theme style directly in [less](). Until here there's nothing new, you have in fact probably already heard about plugins such as wp-less that do the same thing. The news here is the integration with the Customize tool. Each variable used in the less files can be declared as a setting (through the theme_mods API) and can therefore be modified with live previewing in the Customize screen. Each time a setting/variable is changed the theme less files get recompiled in JavaScript and the new compiled styles are injected in the website live preview. This system offers great possibilities in terms both of theme development and theme customization by developers and/or end users. 

The Compiler component add four new types of setting 'tranport':

- 'recompile': it only recompiles the style sheets and inject them in the live preview without any refresh.
- 'recompileAndRefresh': use this when a certain style variable has also effects on the layout, it will refresh the preview (as a normal 'transport => 'refresh'') and also recompile the style sheets.
- 'recompileLater': use this when you want to handle the setting change through JavaScript in a custom way within the preview, maybe mimicking the effect of the recompile (which is usually slower), and wait for the next time a setting will recompile to actually change the variable value in the style sheets. The setting value with this transport will always be posted to the live preview iframe.
- 'none': use this in the unlikely scenario a setting change has no need to be handled in any way and has no direct effect in the live preview.
To support this component themes needs to add a 'styles' array to the PWPcp theme support in the following way:

Todo

Themes can register multiple stylesheets setting all the allowed arguments you would use when using the WordPress 'wp_enqueue_style' function (see [codex]()). The Compiler component uss he same API after having done additional work on your stylesheets. 
See also the [customize-plus--theme]() repository wither as a starter theme or just to see a practical example.
Important to note is that in the less files each '@import' statement must be on a new line. Through PHP they will be inlined to save ajax requests during the load of the Customize page.
Under the hood this component uses custom JavaScript and web workers to run the less.js compiler without freezing the UI. On the PHP side the less-PHP parser will reparse the style sheets server side when saving through the Customize screen or when a '*.less' file has changed. The compiled styles will be placed in 'wp-content/uploads/your-theme-name/stylename.css'.