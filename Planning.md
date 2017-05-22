# Goals
## Events & Statistics
### AS Outage
- partial: all routes for a prefix formerly announced by an AS were withdrawn -> prefixes not reachable anymore
- complete: partial outage for each of the prefixes of an AS -> AS as a whole not reachable anymore
- translates to an isolated node in the routing graph -> observable
- proposed as the initial event for mock up demo because involves only bgpstream
- happens quite frequently, good thing to show in a stream (like https://twitter.com/bgpstream)

### Prefix hijack
- the big prize, we are proposing this as the addition in LNdW demo
- bgpstream.com seems not to check against SPKI (?):
    - "Prefix 190.113.89.0/24, is normally announced by AS264637 Blue Consulting Group, S. A..
But beginning at 2017-05-18 23:34:27, the same prefix (190.113.89.0/24) was also announced by ASN 27884."
    - With rtrlib we can say who is at fault
- Translation from "possible" (bgpstream.com) into "verified" prefix hijack would qualify as a *unique* thing implemented by us

### Statistics
#### SPKI coverage
- if a BGP router announces a hijacked route (doesn't filter it), we can mark this router as "non-validating" and output a percentage value based on that relative to the number of all observed routers.

#### AS size
- http://as-rank.caida.org/?mode0=as-intro#customer-cone
- The customer cone size would be interesting in order to "sort" a view (show the biggest networks)

#### Global statistics
- http://bgp.he.net has a bunch of interesting rankings like:
    - top multiple-origin prefixes
    - number of bogon routes announced
    - overall count of ip addresses announced (China top)

## Implementation goals/considerations

### BGP data acquisition
- The final application shall monitor live BGP data from a range of collectors (ris, routeviews, bgpmon)
- For development, testing and verification it will be able to work on the basis of local data dumps
- Command line parameters should be equivalent to bgpreader and the application should be able to access all supported bgpstream data sources (bgpstream is very flexible)
- It's best to build from a complete RIB dump and then apply the updates following it, otherwise we would have to wait for a long time until we converge. Finding the time of the last RIB dump per collector would be ideal, otherwise initialize with a local file. BGPstream does not seem to offer a ready-made solution for this.
### SPKI verification
- verification against user chosen cache server
- will there be timing issues? (ROA published shortly after announce -> misclassification)
- we have to distinguish between invalid announcements originating at an AS (possibly malicious/accidental) and those just forwarded (normal behavior for a non-verifying BGP router)
### Aggregation & Analysis
- Multiple collectors means we get multiple 'views' on the same route, but at the same time our own view is never guaranteed to be complete
- We will need to build (RIB) & maintain (updates) a (as consistent as possible) view: -> graph structure (?)
- We will want to lookup both by AS number and prefixes: -> fast lookup, finding of relevant graph nodes
- Edges are the routes, they can be valid or not as determined by SPKI
### Presentation
- Display discrete events on a network level (see above)
- Show running statistics about the whole known view or a filtered version
- 3 options concerning presentation:
    - one process allowing switching by keys through views (favored for simplicity)
    - one process collecting & aggregating and then distributing presentation information to 'dumb' processes that only show the results (this would allow to show several views at the same time in tmux) (great flexibility)
    - configure views by command line arguments, not changable during runtime, multiple processes mostly doing the same stuff (worst solution)

- AS numbers and prefixes are cryptic. We should consider showing human readable names:
    - Geolocation (local GeoIP data) for IPs
    - whois information for ASNs: People should see "Verisign (36616)" not just "36616" if possible (we can cache this data)

- There should be a view dedicated to showing 'health' information about a single AS which in our case should default to the DFN (AS680)

# Roadmap

## *22.5.2017*
- Done: read the relevant RFCs
- Done: read the bgpstream & rtrlib papers
- Done: research possible events that can be observed on the data (see goals)
- Done: familiarize ourselves with libbgpstream & rtrlib APIs
- Done: pick a programming language to work in (C++)
- Done: setup a build script with the two libraries and a sample C++ main
- Done: isolate the API accesses into helper classes / wrap them so we can work on data
- Done: replicate basic bgpreader functionality
- Done: make program options conform to the bgpreader interface, so we can work on local data and test cases that we know contain a specific event (e.g. metadata pointing to RIB and update dumps in a cvsfile for test cases)
- TODO: decide on what data structures we need to put the raw data into (see above) in order to be able to observe the events we are considering to detect.
- TODO: pick one or more libraries implementing this data structure (graph, prefix tree, etc.) assuming we go for a ready-made solution (we should)

## *29.5.2017* Meeting with Marcin
- TODO: discuss choice of data structures & implementation
- TODO: setup a unit test framework to make sure the chosen data structures do what we expect them to do
- TODO: decide on *one* observable event to present in the mock-up demo at milestone 2 and discuss this choice with Marcin

## *5.6.2017*
- TODO: reliably detect the chosen event on test data
- TODO: verify that whatever we are doing can be done also on live data
- TODO: setup the necessary glue code to present findings via a console interface (ncurses), think & decide on a presentation layer abstraction

## *12.6.2017* Milestone 2 / presentation mock-up Demo
- TODO: have a prototype running (on common hardware) that demonstrates all 4 major parts of the application: 1) data aquisition (bgpstream) 2) verification (rtrlib) 3) aggregation / making sense of it 4) output / presentation
- TODO: demonstrate, how the application will be able to show more than one thing in a later stage (switching of views)
- TODO: get feedback from the audience regarding the presentation. If they don't understand what it shows, we failed.

## *19.6.2017*
- TODO: widen the scope of observed events / statistics to the point of what we think is maintainable
- TODO: work on detection and make them presentable

## *24.6.2017* LNdW Presentation of first demos + poster
- TODO: create a poster that explains BGP / SPKI to a laymen audience
- TODO: demonstrate a version on a Raspberry Pi which adds events (at least one)/statistics to the mock-up and refines the presentation 

## *26.6.2017*
- TODO: integrate feedback from LNdW
- TODO: [if doing great] As we should be more familiar with BGP by this point, think about something that is *unique* and can be implemented by us. (Keep in mind all the time)

## *3.7.2017* Milestone 3 / Release Candidate 1
- TODO: present the LNdW-demo (+ improvements)
- TODO: test, test, test
- TODO: [if doing great] make sure it is very stable
- TODO: [doing not so great] find out how at what time during the night we have to kill it in order to be running between 9-5
