# Web Annotation Data Model Text Position Selector

## What is it for? What are its Benefits?

The W3C Annotation Data Model is a standard that aims to support the creation, sharing and management of annotations on digital content across the web. Some of the main benefits are:

- Standardization and Interoperability: The model creates a uniform language for annotations, which helps developers and users communicate more effectively by reducing the variety of formats and structures used for annotations. With standardized annotations, data can move between different applications, browsers, or platforms. This means that annotations created in one tool could be seamlessly viewed in another.

- Enhanced Collaboration: Users can annotate shared resources, facilitating group discussions, shared learning, and peer review. Annotations can be made public or private, allowing flexibility in how they’re shared and used.

- Flexible Targeting: The W3C Annotation Data Model allows annotators to select specific segments of a resource (like a word in a long text or a region in an image), making it suitable for precise, contextually relevant notes.

- Metadata Enrichment: It allows additional information about a resource (like comments, corrections, or categorizations) to be associated with it without modifying the original content.


## What are the requirements of following the standard?


## How the standard will be enforced in practice?

Our backend server will have different entities for annotation, body and target. The body will be simply a string, since we will use Text Position Selector the target entity will have start, end, id, type, post and comment attributes. The annotation entity will have id, type, motivation, target, body, creator, created and modified attributes. For frontend and mobile, the user will be able select a text and write the annotation they like. Our apps will keep track of the selected text and act accordingly for each post. If the user confirms the annotation, our apps will send a post request with a json containing target, body, access token and post id or comment id.