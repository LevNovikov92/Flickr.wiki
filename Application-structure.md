Project architecture was developed for the big scalable project and working in a large team

The project is using multi-module structure to separate code by logical meaning, stability and
keep explicit dependencies between components. Additionally, we can specify module owners to
make changes more safety and make the code more maintainable.

Different module levels introducing strict limits for dependencies and help to avoid
wrong architectural solutions, cyclic dependencies and build time increasing, that is very important
for large projects.

Module-levels, purpose and dependencies restrictions specified in [gradle.settings](https://github.com/LevNovikov92/Flickr/blob/master/settings.gradle).
Current module tree picture is provided on [this image](https://github.com/LevNovikov92/Flickr/blob/master/docs/Screen%20Shot%202018-04-01%20at%2011.18.38%20PM.png)

