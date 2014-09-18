<img src="http://navadmc.github.io/SpreadModel/images/SpreadModel%20GUI%20and%20Architecture.svg" width="100%">  
_Image Generated from [Doc](https://docs.google.com/presentation/d/1esot59XBF9Homizs9X3guI1gZMdRaiVoeIG9b88X39o/edit?usp=sharing)_  

This diagram is designed to give you an idea of the top level components at work inside the Animal Disease Spread Model (ADSM).  You should know that the C Engine was developed first and is essentially the same simulation that supports the old NAADSM project.  The User Interface has been completely redone with a Django based front end that uses web technology to create a modern application that runs on any system.  This document mainly focuses on the front end which was made to help users through the process of [creating a scenario](https://github.com/NAVADMC/SpreadModel/wiki/User-Guide:-Entering-a-scenario).  

## Hierarchy of Components
### Viewer
* Viewer is the simplest from a code standpoint since it is a compile of Chromium Web Renderer (used by Google Chrome) in order to get all the capabilities of a browser in a way that will work consistently on every system.  
* This diagram uses the viewer to explain the browser's role in the Django render process.  
* Django stores templates as HTML plus a rendering DSL
    * Render uses `context` variables to post-process the template into normal HTML
    * `context` comes from `views.py` and from `context_processor.py`  
        * You can pass python strings to JavaScript using `context_processor.context['javascript_variables']` which are rendered (declared) in `base.html`
* JavaScript and HTML both access URL end points defined in `urls.py`.  More on that below.  
    * Javascript is in `SpreadModel/static/js`.  Code that should be loaded in all cases is in `spreadmodel.js`.  Page specific code is in it's own file and called from templates.  
* Appearance and layout is all in `SpreadModel/static/css/spreadmodel.css` and uses [Bootstrap 3](http://getbootstrap.com).

### Django Server
* You'll want to read up on the [Django docs](https://docs.djangoproject.com/en/1.6/) and their very useful [tutorial](https://docs.djangoproject.com/en/1.6/intro/tutorial01/).  
* The call structure goes something like this: Urls -> Views -> Models -> Forms + Templates -> Views -> HTML (rinse and repeat)

#### Urls
* `urls.py` is defined in each of the Apps (ScenarioCreator, Results, Settings) and uses [Regular Expressions](https://www.jetbrains.com/pycharm/webhelp/regular-expression-syntax-reference.html) to map URLs to python view methods along with parameters
    * At the moment, `ScenarioCreator.urls.py` is generated programmatically based on `models.py` so that any new models added automatically have urls associated with them.  
    * This is a developer convenience and has to be interpreted prior to using `compile.py` to make a deployable.  

#### Views
* `views.py` is where the bulk of the program's business logic lives.  
* Views fetch the appropriate content from `models.py`, switch on logic and call the template render.
* These files should be thoroughly covered with unit tests.  Make new tests when you add functionality.  
* `new_entry`, `edit_entry` and `model_list` handle the bulk of the pages that you see in ADSM.  The rest of views is all the special cases that take a lot of logic.
* `Results.views.run_simulation` is the method that \:creates\: the C Engine simulation processes that actually do all the hard work in this program. 

#### Models
* `models.py` This file defines the database structure that stores all the input and output variables to the simulation.  
* These files are massive because of the detailed nature of the simulation.  Thankfully, it's also very repetitious, so most can be handled by just a couple functions in `views.py`.  
* Notice that `BaseModel` calls `delete_all_outputs()`.  This is important to ensure that outputs don't get paired with divergent inputs.  Warn the user of the delete wherever possible.
* ForeignKeys to the top level models: Scenario, Disease, Population, ControlMasterPlan are used to give the DB a hierarchical structure that is used in: deletes, comparisons, and new scenario mashups.
* Population has a special parser for XML import.
* Any non-trivial change to models.py needs a migration (see [Readme](https://github.com/NAVADMC/SpreadModel/blob/master/README.md))
    * We used South during the development process, we may drop South if we switch to Django 1.7
* `models.py` in each App is the subject of `ScenarioCreator/router.py` which separates into two databases:
    * Results and ScenarioCreator represent a "Scenario File" and are stored in `activeSession.sqlite3` or any named copy in workspace/
    * Settings maps to the `settings.sqlite3` database and is used to persist program state like filename, process status, and user requests.  Anything that doesn't have to do with a particular scenario should go here.

#### Forms
* `forms.py` is graciously simple.  It was originally programmatically generated by [generate_forms_with_hidden_fields_and_ForeignKeys](https://github.com/NAVADMC/SpreadModel/blob/d8a826ec241fc5ebf9aa3eb493e383752b01bbc5/development_scripts/textscrubber.py#L67).  Now, it has some more detail put in by hand
* Forms specifies _what_ gets put into a model form.  Most importantly, you specify what fields to ignore, and what widgets to use (other than the default) for any field.  
* There's additional layout functionality available through [Crispy Forms](http://django-crispy-forms.readthedocs.org/en/latest/).  Look to ControlProtocolForm for an example.
    * If you are an experienced web dev you may find Crispy Forms redundant.  It won't hurt my feelings if you just use your own Bootstrap layouts.
* One crucial thing that forms defines is the HTML attributes attached to fields.  You need these to hook your javascript behaviors.  
    * As an example, 'visibility-context' hides if the value is false, and 'new-item-url' hooks the js to create a modal popup. 
```python
'disease_prevalence': AddOrSelect(attrs={'data-new-item-url': '/setup/RelationalFunction/new/',
                                         'data-visibility-context': 'use_within_unit_prevalence'})
```

### C Engine
* From the perspective of the Django server, the C Engine is a black box that accepts a DB input and creates stdout text output.  This is by design because the C Engine can also run as an independent command line program.  
* C Engine has its own internal sqlite3 parser to read in the entries from `ScenarioCreator.models` and start a simulation.  
* When the user selects the "Run Simulation" button it routes to `Results.views.run_simulation`
    * From there it creates a number of python Threads to spawn and watch 1 C Engine Process a piece.
    * `simulation_process()` watches the lines streaming off of its C Engine process and adds new database entries each day.  Only the Python modifies the database through Django at this phase.
    * On the last day, the C Engine opens a write connection and populates a series of UnitStat entries with summary information.  
        * Note that we've run into a number of concurrency issues at this step.  
* `Results.output_parser.parse_daily_strings()` is used every simulation day to create a series of `Results.models` instances.  
    * `DailyControls` contains everything that is only once per day.  
    * `DailyByZone`, `DailyByZoneAndProductionType` and `DailyByProductionType` have several copies output each day to match the objects to which they refer.  3 entries for 3 zones etc.
    * `Results.models.py` is nothing but a capture structure defined experimentally by the output from the C Engine.  Modify as necessary
        * Currently, `Results.output_grammar.grammars` holds the best understanding of the C Engine output.  
        * This was determined experimentally in [IPython Notebook](http://ipython.org/notebook.html) using [Output_Tables.ipynb](https://github.com/NAVADMC/SpreadModel/blob/master/development_scripts/Output_Tables.py) (the .py version is more readable if you don't have [IPython Notebook installed](https://store.continuum.io/cshop/anaconda/)).

## Further Information
Your primary source of information should always be the code itself.  I try to use long descriptive names so that the code is as readable as possible.  The long term problem with Documentation and inline comments is that they can become out of sync with the state of the code.  It will be the maintainers responsibility to update Documentation whenever a commit changes something mentioned in the Docs.  

The [GitHub Issues](https://github.com/NAVADMC/SpreadModel/issues?q=is%3Aissue+is%3Aclosed) are a vast historical resource for ADSM.  Use [git blame](https://github.com/NAVADMC/SpreadModel/blame/master/ScenarioCreator/views.py) to identify when code changed and trace that back to the issue, and discussion that created that change.  This gives you access to a temporal record of line by line code that inline comments simply cannot match.  In order for this to continue to be an effective tool you must follow GitHub Etiquette.

### GitHub Etiquette
* Informative commit messages should be complete sentences listing the important parts that changed.
* Include #236 Issue numbers in all of your commits.  It's a rare commit that isn't for an Issue
* Make Issues for everything: discussions, bugs, planned feature, meeting notes that actually result in action items.
* Reference related commit numbers e.g. "Related to #37, depdends on #211" in your issue descriptions.  GitHub will create backtrack links as well.  It's very nice.

If you do all these things, every line of code links to a commit, which links to an issue, which contains a discussion of what is changing and why, which links to a series of commits, which show you the total diff of code that had to change to make that happen.  It's like having a photographic memory that you can share.  Because git history is so informative, I recommend using an IDE like [PyCharm](http://www.jetbrains.com/pycharm/webhelp/viewing-changes-history-for-a-file-or-selection.html) that can "Show Git History for Selection" in your code.