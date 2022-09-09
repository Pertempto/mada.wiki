# Ambitions
The `mada` project has many ambitions:
* To accumulate structured data.
* To build connections between different data items.
* To act as a tool that allows humans to easily process the data and connections.
* To emulate organic knowledge gathering.
* To act as a simple artificial intelligence.

## Notes
* Some of these ambitions are highly ambitious (hahaha), and may never be accomplished.
* At the most basic level, `mada` will operate like a very open-ended relational database.
  * In a normal relational database, data is stored in a very structured way, with very well defined relationships.
  * In `mada`, the goal is to store any type of data.
    * There will also be many types of relationships.
    * The more data points and relationships between data points, the more useful the system will be.
  * Mentally, a relational database usually looks like a series of tables with data stored in column and rows.
  * In `mada`, the mental picture is more like a [bubble diagram](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2F2.bp.blogspot.com%2F-EmxU8BAyMcc%2FUT4h7kh6KvI%2FAAAAAAAAAgU%2FcCzsnarrF5A%2Fs1600%2FBubble%2BDiagram%2BColored.jpg&f=1&nofb=1).
    * The mathematical term is ["directed graph"](https://en.wikipedia.org/wiki/Directed_graph).

# Terms
**Note:** the names of these terms are still fluid and open to change. There may be errors in the documentation that refers to these ideas using different terms.  

These names were borrowed from mathematics, from the mathematical concepts of a [directed graph](https://en.wikipedia.org/wiki/Directed_graph).

## Node
* A singular thing that can be connected to other things.
* In [mathematical terms](https://en.wikipedia.org/wiki/Directed_graph), this can also be called a "vertex" or "point".
* Every node is identified by a unique ID.
* A node can have an optional piece of attached data.
  * This attached data is just stored as raw bytes. The context of the node (its connections) determines how the data should be interpreted.

## Link
* Nodes are connected to each other with links.
* In [mathematical terms](https://en.wikipedia.org/wiki/Directed_graph), these would be called "arcs", "directed edges", "arrows", or "directed lines".
  * Technically, "link" is a term used for undirected graphs, but none of the direct graph terms seem like very intuitive names.
* Every link has a link type ID.
  * This tracks what type of link is connecting the two nodes.
* Every link has two node IDs.
  * The first node is called the "head".
  * The second node is called the "tail".

## Link Type
* There will be a finite set of link types.
  * However, the set of link types that `mada` can understand and use should grow over time.
* Every link type will be identified by a unique ID.
* Every link type will also have a simple shorthand name, to make it easier for humans to refer to them.
* Some example link types:
  * `datatype`
     * The head node includes attached data.
     * The tail node specifies the datatype.
  * `child`
     * The head node is the parent.
     * The tail node is the child.
  * `name`
     * The tail node gives a human-readable name of the head node.

## Example Diagram
The following diagram shows some examples of a few nodes and the links between them.
* Nodes are labeled with their attached data.
  * Nodes that have no attached data are labeled `<>`.
* Link are labeled with their link types
```mermaid
graph TD
    david((<>)) -- name --> david_name
    david -- gender --> gender_male
    david_name((David))
    david -- spouse --> hannah
    
    hannah((<>)) -- name --> hannah_name
    hannah -- gender --> gender_female
    hannah_name((Hannah))
    hannah -- spouse --> david
    
    ethan((<>)) -- name --> ethan_name
    ethan -- gender --> gender_male
    ethan_name((Ethan))
    david -- child --> ethan
    hannah -- child --> ethan
    
    eden((<>)) -- name --> eden_name
    eden -- gender --> gender_female
    eden_name((Eden))
    david -- child --> eden
    hannah -- child --> eden

    rita((<>)) -- name --> rita_name
    rita -- gender --> gender_female
    rita_name((Rita))
    ethan -- spouse --> rita
    rita -- spouse --> ethan

    gender_male((<>)) -- name --> male_en
    gender_male((<>)) -- name --> male_es
    male_en((Male))
    male_es((Hembro))


    gender_female((<>)) -- name --> female_en
    gender_female((<>)) -- name --> female_es
    female_en((Female))
    female_es((Hembra))
```
The diagram models a small family:
* David and Hannah are the parents.
* David and Hannah's children are Ethan and Eden.
* Ethan's wife is Rita.

As you can see, a link graph can quickly become very complicated! This is why a computer is doing the processing!  
In this example system, a query might be "get the wife of the person named David". This shouldn't be too complicated to turn into an DB query of something like (psuedo-code):
```
select the ID of the node that has the gender ((female gender node ID here)) and the "spouse" relationship to someone with the name "David".
```
Very simple relationships can combine to allow calculating more complicated relationships.