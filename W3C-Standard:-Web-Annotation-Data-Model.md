# Web Annotation Data Model Text Position Selector

## What is it for? What are its Benefits?

## What are the requirements of following the standard?


## How the standard will be enforced in practice?

Our backend server will have different entities for annotation, body and target. The body will be simply a string, since we will use Text Position Selector the target entity will have start, end, id, type, post and comment attributes. The annotation entity will have id, type, motivation, target, body, creator, created and modified attributes. For frontend and mobile, the user will be able select a text and write the annotation they like. Our apps will keep track of the selected text and act accordingly for each post. If the user confirms the annotation, our apps will send a post request with a json containing target, body, access token and post id or comment id.