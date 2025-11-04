Project: online-shop
Authors: Michael Kölling and David J. Barnes

This project is part of the material for the book

   Objects First with Java - A Practical Introduction using BlueJ
   Seventh edition
   David J. Barnes and Michael Kölling

This project implements a small part of an online sales system (such as Amazon.com).
The current project is concerned only with customer comments for sales items. It contains
code to create, store, show and manipulate customer comments.

NOTE: There are several serious errors to be found in these classes.

Lab I
1. The list increases correctly. I've added 3 comments which means there are indexes 0, 1, 
and 2. Inputting index 3 does nothing as there's no 4th comment

2. showInfo() does seem to work as intended. It shows the item's name and price and the 3 
comments I've inserted (john, juan, qwerty) and their ratings and comments correctly. For an item 
without comments, it just shows the item's information as it should.

3. getNumberOfComments() works. It returns 3, the amount I've inserted.

4. If i inserted a new comment with an already used author (john in this case), it rejects it. 
It also doesn't show that comment when I call showInfo().

5. Adding comments with ratings from 1-5 works normally. A comment with a 1 star rating prints 
one star. Same for a 5 star rating comment.

6. addComment() specifies that only ratings 1-5 are. Adding a rating of 6 correctly gets rejected. 
When I add a rating of 0 (below the minimum) however, the program still returns true and adds 
a comment with a rating of 0, which shouldn't happen.

7. upvoteComment() and downvoteComment() both work without error. Say a comment with no votes 
gains an upvote, so "Voted as helpful:" increases by one. If I downvote, it'll lose one upvote, 
so it goes back to zero.

8. The comment with the most upvotes is "qwerty" with a count of 2 upvotes. calling 
findMostHelpfulComment() correctly returns that comment, along with its rating and vote count.

9. Calling findMostHelpfulComment() while there are no comments returns an error:
java.util.NoSuchElementException:
null (in java.util.Araylist$ltr)

Ideally, the program would simply return a message saying there aren't any comments.

10. By changing the 0 in "return rating < 0 || rating > 5; to 1" in ratingInvalid(), the code 
will now reject ratings below 1.

I've added if(it.hasNext()) checking whether an item has comments. If there are no comments, 
calling findMostHelpfulComment() will only return null instead of an error.

11.
Positive tests: steps 5, 7
Negative steps: steps 4, 6, 9