# [Phase 2 Requirements](https://github.com/isel-leic-ls/1617-2-common/wiki/phase2)
## What has changed?
First it was started by doing the additional commands.

Once additional commands were done, it was implemented the possibility of Paging, selecting how many entries the user wants to see by page. Implementing paging was required a change in the query statements, as an add of ORDER statement and an add of OFFSET/FETCH statement where the offset would skip the first n rows and the fetch would limit the top rows after the offset.

Now that the paging was implemented, it was started to work in the different kind of possible visualizations. At this point, we had to change the way that we structurized the project.It was felt the need of representing the content that came from database in entities, before it was represented by an Pair<String[], ArrayList<String[]>> but now it's represented by an Course or an Arraylist of Courses for example, so for this we had to map in java each entity and create corresponding mapper that would know how to create the entity that came from database.

So now that the entites were represented in java, it was created an group of views(TextPlain, Html, Json) for each command.Each view can interpretate the result and create a instance of it's Printer to show the result.Printers know how to print each type of visualization(TextPlain, Html, Json) to output or a file in correct form.

Textplain Printer has a table or a list that was defined before in view classes and will go throught them printing its elements.

Html Printer has a table or a list that was defined before in view classes and a created tree with html nodes, and it will go trought the table or list and adds its elements to the html tree where each element knows how to print himself.

Json Printer has an json value(it was created an hierarchy of json types) that was defined before in view classes and it knows how to print itself and it's fields.