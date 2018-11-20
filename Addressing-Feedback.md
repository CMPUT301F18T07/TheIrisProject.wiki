### Received Feedback

1: Add notes for 'problem' and 'record' classes (models). Controllers should have comments block for good understanding.

2: SlideShow Activity should have a comment. Also, add a comment box where necessary.

3: Some texts go beyond the bounding box. You should fix this.

4: Under Activity Label, there are many diagrams and it is not clear that which diagram is doing what. I think that among them one is a dependency diagram. But it is not stated in the diagram. Add a short description.

5: Here you can find one good example of a UML: https://github.com/CMPUT301F17T13/cat-is-a-dog/wiki/UML-Class-Diagram

6: If you can include all the models, views and controllers within a large image and show the connectivity among them, then that would be good. Now you only have separated image of models, views, and controllers.

7: You can use another class for maintaining connection and other common activities with Elasticsearch server. It can be a controller class.

### Fixes Done

1: Documentation for problem, record classes and controllers have been added.

2: Slideshow activity has yet to be implemented. Will address this on project part 5.

3-6: UML has been updated, addressing these issues.

7: Currently working on making connection controller for all elasticsearch use. 
Existing task and controllers that fall under this category will be migrated to an Elasticsearch Controller.