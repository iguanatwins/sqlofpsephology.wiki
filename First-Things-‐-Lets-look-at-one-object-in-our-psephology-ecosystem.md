# Part 1 Starting with a singular object in our election results ecosystem

Welcome to our psephology focused course on Structured Query Language, Relational Databases and Entity Relationship Diagrams. This course will look to bring together how to query, with how querying works and how the architecture (how the data is structured both within and between tables) enables us and applications to produce a result set or an answer to a question.

Usually courses focus on how to query, and architecture is considered an optional add on that's considered fairly advanced. But the architecture is essential part of the implementation of a database and relies on subject area (or domain in the software world) knowledge which must be imparted to the designers of the database, it may also require knowledge on how it intends be used to optimise queries. This is a form of information management. I think this may give better context to how operations on the database function especially if you are coming to this as a domain expert, rather than as someone interested in computer operations.

The objects[1] I refer to in the title, in the database world are referred to as entities when we talk about the architecture, but can also be referred to as tables which is usually what we call them when we are referring to the physical implementation. The entities can be real physical objects. For example PlanOn will have one or multiple tables which organise the physical parliamentary estate infrastructure in a searchable manner, rooms will have unique addresses, and infrastructure within those rooms will be findable via the room (I hope), with their own unique identifiers. Objects can also be non-physical things, an organisation structure, while it feels permanent at least at the high level i.e. the two houses exist, and their are rules as to how services must be organised for them. This is is represented as an object (or entity) with an internal structure we must represent. Concepts such as time and other forms of measurement have to be represented as objects with rule sets which relate to how the organisation or even specific functions of the organisation require time to be organised - the egg timer is a good example of this. Basically everything we want to count or measure must be organised within an entity, and each of these items must have a **unique key** to enable it to be returned in a singular form or to be easily counted within an aggregate.

**This brings us to our first practical bit:**

Lets return the contents of a table, candidacies, from the election results database Micheal has provided
https://psephology-datasette-f3e7b1b7eb77.herokuapp.com/psephology 

```

select * from candidacies

```

Some quick notes if you've never run a query:
1. this is a select all statement it returns all the information in your table.
2. all queries start with a select (even if we don't have a table)
3. the word after from is the main table we want to return the results from (we'll get into multiple tables next time), if we have a table we're referring to from will always be included.

(sometimes before the table name you might put what's called the schema, you can kind of think of this as the folder the table is in, it's just a way of organising datasets that may not relate to each other or you need to separate). This isn't something we can do with our queries here.)

We can limit the results we return through adding the limit clause.

'''
select * 
from candidacies 
limit 25
```
This is used limit returns if you loading pages, but we sometime use it if the data source is large and we don't want to wait for the return.

The unique key (or primary key) enables what is called an index, there are few different ways to implement these, that are not massively important here, but basically it can speed up your search by sorting your information in certain ways. Unique ids also enable us to tell the number of individual objects.

Because we cannot confirm whether a candidate has stood across multiple elections, i.e. we cannot confirm the same Lord Buckethead is standing in each election[2], candidacies are all treated as unique so the id is unique.

So,

```
select count(*)
from candidacies
```

is the same as

```
select count(id)
from candidacies
```
which is also the same as

```
select count(distinct id)
from candidacies
```



While for member_id column this is a non-unique key (i.e. the value can occur ore than one time in the column) as a member can have stood as a candidate in more than one election.

```
select count(*)
from candidacies
```

is **not** the same as

```
select count(member_id)
from candidacies
```

and is **not** the same as

```
select count(distinct member_id)
from candidacies
```

Sometimes the unique key is set across more than one column (don't think this db has an example of this), so for example if ID referred to a candidate rather than a candidacy you might use a key with an election ID or some kind of coded date to differentiate between the different times a candidate stood.


Anyway while counting all of the items in a table is fantastic, and you should probably do it initially when you come across a new table for the first time for all our IDs (at least the ones you're interested in), you might want to actually answer a specific question. 

This brings us to entities have attributes, this can be thought of as a name for the columns in the table and the information those columns hold. Attributes are not that different from the common usage understanding, just as when describing an animal you have seen you may describe how many legs it has, if has fur or not, here we think of the key features we need to record about our object to convey the information we would like. The table we have just queried is interesting because it only deals with historical candidacies. If it was to enable live recording of candidacies it would probably need to look a bit different. So a candidacy must have an outcome, it must have a result position, a vote share etc. The last two outcomes are numerical so in theory you could sum them or give an average (but unlikely because of the kind of data), the first one acts as a category value. Attributes are better as categories because again they enable counting by something, while descriptions and other variable text can only be used to give information about 1 record. (Although this is partly what all the generative AI bits is an attempt to do is summarise free written text, and some people try to do other things with ML or more basic things but it's not advisable [3]). Not only does it allow us to summarise, but it also allows us to be selective about results, so we can say we only want to count result relating to winning or losing candidacies.


**On to our first interesting query: Which candidate family name has the most successful candidacies and how many MPs is that associated with (where we have this information recorded - only started in 2010 general election [4])**

```
select candidate_family_name, is_winning_candidacy, count(*) as 'count_of_candidacies', count(distinct member_id) as 'member_count'
from candidacies
where is_winning_candidacy = '1' -- this is a boolean 
and candidate_family_name != '' --!= not equal to, this removes all the blanks which would win
group by candidate_family_name, is_winning_candidacy --all the columns you will summarise the counts by
order by member_count desc --order by funny part of this will discuss, desc give the most first

```
'order by' is the only part of this statement which can refer to the member_count or count_of_candidacies. If you try to do this on the where you will return an error.

Example:
```
select candidate_family_name, is_winning_candidacy, count(*) as 'count_of_candidacies', count(distinct member_id) as 'member_count'
from candidacies
where is_winning_candidacy = '1' -- this is a boolean 
and candidate_family_name != '' --!= not equal to, this removes all the blanks which would win
and count_of_candidacies > 41 -- this will break your query and the query editor will shout at you in red
group by candidate_family_name, is_winning_candidacy --all the columns you will summarise the counts by
```

You may have noticed the result set is ordered by, not returning the singular result with the greatest value. This can be acheived through having clause.

```
select candidate_family_name, is_winning_candidacy, count(*) as 'count_of_candidacies', count(distinct member_id) as 'member_count'
from candidacies
where is_winning_candidacy = '1' 
and candidate_family_name != '' 
group by candidate_family_name, is_winning_candidacy
having count(*) > 41
```
While the above does not look amazingly useful as you would have had to run the first query to find the value, we'll com back to later why we have to do odd things like this.

**Which family name has had the largest vote share?**
```
select candidate_family_name, is_winning_candidacy, count(*) as 'count_of_candidacies', count(distinct member_id) as 'member_count', max(vote_share) AS 'largest_candidate_vote_share'
from candidacies
where is_winning_candidacy = '1'
and candidate_family_name != ''
group by candidate_family_name, is_winning_candidacy 
order by largest_candidate_vote_share desc 
```

As you can see aggregate functions like count and max they have the same format (it's not super different from excel). Other functions include:

	* min()

	* sum()

	* average()

You can do other mathematical functions, divide, multiply, add, power of, modulus just add the symbols:

	* /

	* *

	* +

	* -

	* ^ *<followed by the number i.e. ^2 for squared>*

	* % *<this is for finding the remainder of a number, 3%2 is 1 >*

There are some other mathematical function which have written functions like the aggregates, which you can look up here: https://www.postgresql.org/docs/current/functions-math.html.

Just on that note - we are using what is called postgres sql, in this class, there are different flavours of SQL. The concepts and the structure are the same although there are varients in the functions, or certian ways of doing things can be different. But postgress is very similar to the SQL we use for large on prem databases SQL Server or Oracle. MySQL is a little different than the rest, but the ideas and rules in this will apply. 


**We'll come up with a couple of questions and then work through them **



[1]: I have become enamoured with a philosophy Object Orientated Philosophy which describes the world between objects and their relations https://pmc.ncbi.nlm.nih.gov/articles/PMC10365332/pdf/10.3184_003685013X13691199842803.pdf, this is very similar to how we describe a domain to create software.
[2]: Which I am informed he's not?
[3]: Please let me tell you about some knowledge I have about this relating to counting knife crime where they wanted to do this with the free text they use when the police record a summary of the crime they believe a crime was commited, turns out no one knew what they wanted to count.
[4]: Funnily enough this is the first election I voted in.