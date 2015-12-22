
You may have faced with the times you have some pictures that needs to be shown on UITableView. Today, I’m going to demonstrate a pattern(pretty good one actually) that you may use while creating TableViews. I have been using this pattern for months and it improves the responsiveness of the table view.
What you will learn in this post are how to use UITableViewDelegate and UITableViewDataSource in UIViewController, how to fetch the image from the specified URL using GCD(General Central Dispatch), a little caching tricks, and update UI.
