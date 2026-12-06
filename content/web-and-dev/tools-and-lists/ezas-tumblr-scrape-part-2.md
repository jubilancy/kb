---
title: "Ezas Tumblr Scrape (part 2 of 2)"
description: "// And it probably doesn't belong right here."
info: "Use when you want the owner's saved reference notes on this subject."
category: "reference"
tags: ["tools", "reference", "apps", "web-and-dev"]
concepts: ["Ezas Tumblr Scrape"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-2"
sources: ["llm-raw-1/code/userscripts/Ezas-Tumblr-Scrape.md (lines 4-2225)"]
aliases: ["Ezas Tumblr Scrape", "code/userscripts/Ezas-Tumblr-Scrape"]
related: ["[[web-tools-and-utilities]]", "[[ezas-tumblr-scrape-part-1]]"]
word-count: 9334
draft: false
---

<!-- source: llm-raw-1/code/userscripts/Ezas-Tumblr-Scrape.md (lines 4-2225) -->

    // And it probably doesn't belong right here.
    // Fuck it, nobody's using this unless they read the source code. Gotta build something twice to build it right.

    // Create divs for each post, so they can be fetched and inserted asynchronously
    post_urls.forEach( (url) => {
        let new_div = document.createElement( 'div' );
        new_div.id = '' + url;
        document.body.appendChild( new_div );
    } )

    // Something in here is throwing "Promise rejection value is a non-unwrappable cross-compartment wrapper." I don't even know what the fuck.
    // Apparently Mozilla doesn't know what the fuck either,  because all discussion of this seems to be 'well it ought to throw a better error.'
    // Okay somehow this happens even with everything past 'console.log( order_array );' commented out, so it's not actually a wrong thing involving the Promise nest. Huh.
    // It's the for loop.
    // Is it because we try using location_list.length? Even though it's a global array and not a Promise? And console.log() has no problem... oh, console.log quietly chokes.
    // I'm trying to grab a sitemap2 that doesn't exist because I was being clever in opposite directions.
    // Nope, still shits the bed, same incomprehensible error. Console.log shows location_list has... oh goddammit. location_list was the local variable; post_urls is the global.
    // Also array.concat doesn't work for some reason. post_urls still has zero elements.
    // Oh for fuck's sake it has no side effects! You have to do thing=thing.concat()! God damn the inconsistent behavior versus array.push!

    // We now get as far as chain=chain.then and the first console.log('foobar'), but it happens exactly once.
    // Splicing appears to happen correctly.
    // We enter responses.map, and the [body of post, post url] array is passed correctly and contains right-looking data.
    // Ah. links_from_text is not a function. It's links_from_page. Firefox, that's a dead simple error - say something.

    // Thumbnails? True thumbnails, and only for tumblr images with _100 available. Still inadvisable for the whole damn tumblr at once.
    // So limit that to single-sitemap modes (like linking out to 1000-pages-at-once monolithic scrapes) and call it good. 500 thumbnails is what /archive does anyway.

    // Terrible fix for unique tags: can I edit CSS from within the page? Can I count inside that?
    // I'd be trying to do something like <tag id='my_art>my_art</tag> and increment some tags['my_art'] value - then only show <tag> with a corresponding value over one.

    // Utter hack: I need to get the text of each /post to go above or below it. The key is options_map( 'story' ) == true.
    // Still pass it as a "link" string. Prepend with \n or something, a non-URL-like control character, which we're okay to print accidentally. Don't link that "link."
    // /mobile might work? Photosets show up as '[video]', but some text is in the HTML. Dunno if it's everything.
        // Oh god they're suddenly fucking with mobile.
        // In /mobile, get everything from '</h1>' to '<div id="navigation">'.

    var simultaneous_fetches = 25;
    var order_array = new Array;         // No reason to show immediate results, so fill with n, n, n until the sum matches the number of URLs.
    for( x = post_urls.length; x > simultaneous_fetches; x -= simultaneous_fetches ) {
        order_array.push( simultaneous_fetches );
    }

    if( x != 0 ) { order_array.push( x ); }         // Any remainder from counting-down for() loop becomes the last element

//    console.log( order_array );
//    order_array = [5,5];         // Debug - limits fetches to just a few posts

    var chain = Promise.resolve(0);         // Empty promise so we can use "then"

    order_array.forEach( (how_many, which_entry) => {
        chain = chain.then( s => {
//            console.log( 'foobar' );
            var subarray = post_urls.splice( 0, how_many );         // Shift some number of elements into a separate array, for partial array.map
//            console.log( 'foobar2', subarray );
            return Promise.all( subarray.map( post_url =>
                Promise.all( [ fetch( post_url, { credentials: 'include' } ).then( s => s.text() ), post_url ] )         // Return [body of post, post URL]
            ) )
        } )
        . then( responses => responses.map( s => {
//                console.log( 'foobar3', s );
                var post_url = s[1];
                // var url_array = soft_scrape_page_promise( s[0] )         // Surprise, this is a promise now
                // Wait, do I need it to be a promise? Because otherwise I might prefer to use links_from_text().
                var sublinks = links_from_page( s[0] );

                let tag_links = sublinks.filter( return_tags );         // Copy tags into some new array. No changes to other filters required! (Test on eixn, ~2000 pages.)
                tag_links = tag_links.filter( u => u.indexOf( '?ezastumblrscrape' ) < 0 );

                // Do we want to filter down to images for this scrape function? It's not necessarily displaying them.
                // Arg, you almost have to, to filter out the links to tumblrs that reblogged each post.
                sublinks = sublinks.filter( s => { return s.indexOf( '.jpg' ) > 0 || s.indexOf( '.jpeg' ) > 0 || s.indexOf( '.png' ) > 0 || s.indexOf( '.gif' ) > 0; } );

                sublinks = sublinks.filter( tumblr_blacklist_filter );             // Remove avatars and crap
                sublinks = sublinks.map( image_standardizer );     // Clean up semi-dupes (e.g. same image in different sizes -> same URL)
                sublinks = sublinks.filter( novelty_filter );                 // Global duplicate remover

//                sublinks = sublinks.concat( tag_links );         // Add tags back in. Not ideal, but should be functional.

                if( options_map.story ) {
                    // Janky last-ditch text ripping, because Tumblr is killing NSFW sites:
                    // Assume we're using /mobile. Grab everything between the end of the blog name and the standard navigation div.
    //                let story_start = s[0].indexOf( '</h1>' ) + 5;
                    let story_start = s[0].indexOf( '<p>' ) + 3;          // Better to skip ahead a bit instead of showing the <h2> date
                    let story_end = s[0].indexOf( '<div id="navigation">' );
                    let story = s[0].substring( story_start, story_end );
                    // Problem: images are still showing up. We sort of don't want that. Clunk.
                    story = story.replace( /<img/g, '<notimg' );  // Clunk clunk clunk get it done. It is extreme go horse time.
                    // I should really convert inline images to links.
                    // Embedded videos what the fuck?
                    story = story.replace( /<iframe/g, '<notiframe' );  // Clunk clunk clunk!
                    story = story.replace( /<style/g, '<notstyle' );  // CLUNK CLUNK.
                    //story = story.replace( /<span/g, '<notspan' );  // Clunk?        // Oh, no. It's the /embed crap.
                    sublinks.push( story );         // This is just an array of strings, right?
    //                console.log( story );         // DEBUG
                }

                // Oh right, this doesn't really return anything. We arrange and insert HTML from here.
                var bulk_string = "<br><a href='" + post_url + "'>" + post_url + "</a><br>";         // A digest, so we can update innerHTML just once per div
                sublinks.forEach( (link) => {
                    let contents = link;
                    if( options_map.thumbnails == 'xml' && link.indexOf( '_1280' ) > -1 ) {         // If we're showing thumbnails and this image can be resized, do, then show it
                        let img = link.replace( '_1280', '_100' );
                        contents = '<img src=' + img + '>' + link;         // <img> deserves a class, for consistent scale.
                    }
                    this_link = '<a href ="' + link + '">' + contents + '</a><br>';

                    // How is this not what's causing the CSS bleed?
//                    if( link.substring(0) == '\n' ) {         // If this is text
                    if( link.indexOf( '\n' ) > -1 ) {         // If this is text
                        this_link = link;
                    }

                    bulk_string += this_link;
                } )

                var tag_string = "";

                tag_links.forEach( (link) => {
//                    let tag = link.split( '/tagged/' )[1]
                    tag_string += '#' + link.split( '/tagged/' )[1] + ' ';
                } )
                bulk_string += tag_string + "<br>";

                // Tags should be added here. If we have them.
//                console.log( bulk_string );
                document.getElementById( '' + post_url ).innerHTML = bulk_string;         // Yeeeah, I should probably create these div IDs before this happens.
                // And here's where I'd increase the page counter, if we had one.
                // Let's use order_array to judge how done we are - and make it a percent, not a page count. Use order_array.length and pretend the last element's the same size.
//                document.getElementById( 'pagecounter' ).innerHTML = '%';
                // No wait, we can't do it here. This is per-post, not per-page. Or... we could do it real half-assed.
            } )
        )
        .then( s => {         // I don't think we take any actual data here. This just fires once per 'responses' group, so we can indicate page count etc.
            let completion = Math.ceil( 100 * (which_entry+1) / order_array.length );         // Zero-ordinal index to percentage. Blugh.
            document.getElementById( 'pagecounter' ).innerHTML = '' + completion + '%';
        } )
    } )

    // "Promises allow a flat execution pattern!" Fuck you, you liars. Look at that rat's nest of alternating braces.
    // If you've done all the work in spaghetti functions somewhere else, maybe it's fine, but if you want code to happen where it fucking starts, anonymous functions SUCK.

}

// ------------------------------------ Post-by-post scraper with embedded images ------------------------------------ //

// Scrape each page for /post/ links, scrape each /post/ for content, display in-order with less callback hell
// New layout & new scrape method - not required to be compatible with previous functions
function new_embedded_display() {
    if( isNaN( parseInt( options_map.startpage ) ) || options_map.startpage <= 1 ) { options_map.startpage = 1; }

    mydiv.innerHTML += "<center>" + html_previous_next_navigation() + "<br><br>" + html_page_count_navigation() + "</center><br>";
    document.getElementById("bottom_controls_div").innerHTML += "<center>" + html_page_count_navigation() + "<br><br>" + html_previous_next_navigation() + "</center>";

    // Links out from this mode - scrapewholesite, original mode, maybe other crap
    //mydiv.innerHTML += "This mode is under development and subject to change.";        // No longer true. It's basically feature-complete.
//    mydiv.innerHTML += " - <a href=" + options_url( { everypost:false } ) + ">Return to original image browser</a>" + "<br>" + "<br>";
    mydiv.innerHTML += "<br>" + html_ezastumblrscrape_options() + "<br><br>";

    // "Pages 1 to 10 (of 100) from http://example.tumblr.com"
    mydiv.innerHTML += "Pages " + options_map.startpage + " to " + (options_map.startpage + options_map.pagesatonce - 1);
    if( !isNaN(options_map.lastpage) ) { mydiv.innerHTML += " (of " + options_map.lastpage + ")"; }
    mydiv.innerHTML += " from " + site_and_tags + "<br>";

    mydiv.innerHTML += image_size_options() + "<br><br>";
    mydiv.innerHTML += image_resolution_options() + "<br><br>";

    // Messy inline function for toggling page breaks - they're optional because we have post permalinks now
    mydiv.innerHTML += "<a href='javascript: void(0);' class='interactive'; onclick=\"(function(o){ \
        let mydiv = document.getElementById('maindiv'); \
        if( mydiv.className == '' ) { mydiv.className = 'showpagelinks'; } \
        else { mydiv.className = ''; } \
        })(this)\">Toggle page breaks</a><br><br>";

    mydiv.innerHTML += "<span id='0'></span>";         // Empty span for things to be placed after.
    posts_placed.push( 0 );         // Because fuck special cases.

    // Scrape some pages
    for( let x = options_map.startpage; x < options_map.startpage + options_map.pagesatonce; x++ ) {
        fetch( site_and_tags + "/page/" + x, { credentials: 'include' }  ).then( r => r.text() ).then( text => {
            scrape_by_posts( text, x );
        } )
    }
}

// Take the HTML from a /page, fetch the /post links, display images
// Probably ought to be despaghettified and combined with the above function, but I was fighting callback hell -hard- after the last major version
// Alternately, split it even further and do some .then( do_this ).then( do_that ) kinda stuff above.
function scrape_by_posts( html_copy, page_number ) {
//    console.log( page_dupe_hash );         // DEBUG
    let posts = links_from_page( html_copy );         // Get links on page
    posts = posts.filter( link => { return link.indexOf( '/post/' ) > 0 && link.indexOf( '/photoset' ) < 0; } );         // Keep /post links but not photoset iframes
    posts = posts.map( link => { return link.replace( '#notes', '' ); } );         // post/1234 is the same as /post/1234#notes
    posts = posts.filter( link => link.indexOf( window.location.host ) > 0 );         // Same-origin filter. Not necessary, but it unclutters the console. Fuckin' CORS.
    if( page_number != 1 ) { posts = posts.filter( novelty_filter ); }        // Attempt to remove posts linked on every page, e.g. commission info. Suffers a race condition.
    posts = remove_duplicates( posts );         // De-dupe
    // 'posts' now contains an array of /post URLs

    // Display link and linebreak before first post on this page
    let first_id = posts.map( u => parseInt( u.split( '/' )[4] ) ).sort(  ).pop();         // Grab ID from its place in each URL, sort accordingly, take the top one
    let page_link = "<span class='pagelink'><hr><a target='_blank' href='" + site_and_tags + "/page/" + page_number + "'> Page " + page_number + "</a>";
    if( posts.length == 0 ) { first_id = 1; page_link += " - No images found."; }         // Handle empty pages with dummy content. Out of order, but whatever.
    page_link += "<br><br></span>";
    display_post( page_link, first_id + 0.5 );         // +/- on the ID will change with /chrono, once that matters

    posts.map( link => {

        fetch( link, { credentials: 'include' } ).then( r => r.text() ).then( text => {

            let sublinks = links_from_page( text );
            sublinks = sublinks.filter( s => { return s.indexOf( '.jpg' ) > 0 || s.indexOf( '.jpeg' ) > 0 || s.indexOf( '.png' ) > 0 || s.indexOf( '.gif' ) > 0; } );
            sublinks = sublinks.filter( tumblr_blacklist_filter );             // Remove avatars and crap
            sublinks = sublinks.map( image_standardizer );     // Clean up semi-dupes (e.g. same image in different sizes -> same URL)
            sublinks = sublinks.filter( novelty_filter );                 // Global duplicate remover
            // Oh. Photosets sort of just... work? That might not be reliable; DownThemAll acts like it can't see the iframes on some themes.
            // Yep, they're there. Gonna be hard to notice if/when they fail. Oh well, "not all images are guaranteed to appear."
            // Videos will still be weird. (But it does grab their preview thumbnails.)
            // Wait, can I filter reblogs here? E.g. with a ?noreblogs flag, and then checking if any given post has via/source links. Hmm. Might be easier in /mobile pages.

            // Seem to get a lot of duplicate images? e.g. both
            // https://media.tumblr.com/tumblr_m2gktkD7u31qdcy3io1_640.jpg and
            // https://media.tumblr.com/tumblr_m2gktkD7u31qdcy3io1_1280.jpg
            // Oh! Do I just not handle _640?

            // Get ID from post URL, e.g. http//example.tumblr.com/post/12345/title => 12345
            let post_id = parseInt( link.split( '/' )[4] );         // 12345 as a NUMBER, not a string, doofus

            if( sublinks.length > 0 ) {         // If this post has images we're displaying -
                let this_post = new String;
                sublinks.map( url => {
                    this_post += '<span class="container">';
                    this_post += '<a target="_blank" id="' + encodeURI( url ) + '" href="' + url + '">';
                    this_post += '<img onerror=\'' + error_function( url ) + '\' id="'+url+'" src="' + url + '"></a>';
                    this_post += '<span class="postlink"><a target="_blank" href="' + link + '">Permalink</a></span></span> ';
                } )
                display_post( this_post, post_id );
            }

        } )

    } )
}

// Place content on page in descending order according to post ID number
// Consider rejiggering the old scrape method to use this. Move to 'universal' section if so. Alter or spin off to link posts instead?
// Turns out I never implemented ?chrono or ?reverse, so nevermind that for now.
// Remember to set options_map.chrono if ?find contains /chrono or whatever.  
function display_post( content, post_id ) {
    let this_node = document.createElement( "span" );
    this_node.innerHTML = content;
    this_node.id = post_id

    // Find lower-numbered node than post_id
    let target_id = posts_placed.filter( n => n <= post_id ).sort(  ).pop();         // Take the highest number less than (or equal to) post_id
    if( options_map.find.indexOf( '/chrono' ) > 0 ) {
        target_id = posts_placed.filter( n => n <= post_id ).sort(  ).shift();          // Take the... fuck... lowest? What am I doing again?
        // Fuuuck, this is really inconsistent. Nevermind the looney-toons syntax I used here, =>n<=.
        // Screw it, use the old scraper for now.
    }
    let target_node = document.getElementById( target_id );

    // http://stackoverflow.com/questions/4793604/how-to-do-insert-after-in-javascript-without-using-a-library
    target_node.parentNode.insertBefore( this_node, target_node );         // Insert our span after the lower-ID node
    posts_placed.push( post_id );         // Remember that we added this ID

    // No return value
}

// Return ascending or descending order depending on "chrono" setting
// function post_order_sort( a, b )

// ------------------------------------ Specific handling for www.tumblr.com (tag search, possibly dashboard) ------------------------------------ //

// URLs like https://www.tumblr.com/tagged/wooloo?before=1560014505 don't follow easy sequential pagination, so we have to (a) be linear or (b) guess. First whack is (a).
// Tumblr dashboard is obvious standardized, so we can make assumptions about /post links in relation to images.
// We do not fetch any individual /posts. We can't. They're on different subdomains, and Tumblr CORS remains tight-assed. But we can link them like in the post scrape mode.
    // Ooh, I could maybe get "behind the jump" content via /embed URLs. Posts here should contain the blog UUID and a post number.

// Copied notes from above:
// https://www.tumblr.com/tagged/homestuck sort of works. Trouble is, pages go https://www.tumblr.com/tagged/homestuck?before=1558723097 - ugh.
    // Next page is https://www.tumblr.com/tagged/homestuck?before=1558720051 - yeah this is a Unix timestamp. It's epoch time.
    // https://www.tumblr.com/dashboard/2/185117399018 - but this one -is- based on /post numbers. Tumblr.com: given two choices, take all three.
    // Being able to scrape and archive site-wide tags or your own dashboard would be useful. Dammit.
        // Just roll another mode into this script. It's already a hot mess. The new code just won't run on individual blogs.
// Okay, so dashboard and site-wide tag modes.
    // Dashboard post numbers don't have to be real post numbers. Tag-search timestamps obviously don't have to relate to real posts.
    // We de-dupe, so overkill is fine... ish. Tumblr's touchy about "rate limit exceeded" these days.
// Tag scrape would be suuuper useful if we can grab blog posts from www.tumblr.com. Like "hiveswapcomicscontest."

// Still no luck on scraping dashboard-only blogs. Bluh.
    // This is so aggravating. I can see the content, obviously. "View page source" just returns the dashboard source. But document.body.outerHTML contains the blog proper.
// Consider /embed again:
    // https://embed.tumblr.com/embed/post/4RwtewsxXp-k1ReCcdAgXg/185288559546?width=542&language=en_US&did=a5c973d33a43ace664986204d72d7739de31b614
    // This works but provides no previous/next link. (We need the ID, but we can get it from www.tumblr.com, then redirect.)
// Using DaveJaders for testing. https://davejaders.tumblr.com/archive does not redirect, so we can use that for same-origin fetches. Does /page stuff work?
    // fetch( '/' ).then( r => r.text() ).then( t => document.body.outerHTML = t ) - CORS failure. "The Same Origin Policy disallows reading the remote resource at https://www.tumblr.com/login_required/davejaders . (Reason: CORS header ‘Access-Control-Allow-Origin’ missing)." Fuck me again, apparently.
// Circle back to dashboard-only blogs by showing the actual content. Avoid clearing body.innerHTML, let Tumblr do its thing, interact with the sidebar deal.

// I could still estimate page count, using a binary search. Assuming constant post rates.
    // Or, get fancy, and estimate total posts from time between posts on sparse samples. Each fetch is ten posts in-order.
    // It does say "No posts found." See https://www.tumblr.com/tagged/starlight-brigade?before=1503710342
    // Between the ?before we fetch and the Next link, we have the span of time it took for ten posts to be made. I would completely exclude the "last" page, if found.
    // I guess... integrate in blocks? E.g., given a data point, assume that rate continues to the next data point. Loose approximations are fine.
    // E.g. push timestamp/rate pairs into an array, sort by timestamp, find delta between each timestamp, and multiply each rate by each period. One period is bidirectional.
    // Lerping is not meaningfully harder. It's the above, plus each period times half the difference between the rates at either end of that period.
// Specific date entry? input type = "date".
    // Specific date entry is useful and simple enough to finish before posting a new version. Content estimation can wait.
    // Oh, idiot: make the "on or before" display also the navigation mechanic.

// We now go right here for any ?ezastumblrscrape URL on www.tumblr.com. Sloppy but functional.
function scrape_www_tagged( ) {
    // ?find=/tagged/whatever is already populated by existing scrape links, but any ?key=value stuff gets lost.
    // (If no ?before=timestamp, fetch first page. ?before=0 works. Some max_int would be preferable for sorting. No exceptions needed, then.)
    is_first_page = false;         // Implicit global, eat me. Clunk.
    if( isNaN( options_map.before ) ) {
        options_map.before = parseInt( Date.now() / 1000 );          // Current Unix timestamp in seconds, not milliseconds. The year is not 51413.
        is_first_page = true;
    }
    if( options_map.before > parseInt( Date.now() / 1000 ) ) { is_first_page = true; }         // Also handle when going days or years "into the future."

    // Standard-ish intial steps: clear page (handled), add controls, maybe change window title.
    // We can't use truly standard prev/next navigation. Even officially, you only get "next" links. (Page count options should still work.)
    let www_tagged_next = "<a class='www_next' href='" + options_url() + "'>Next >>></a>";
    let pages_www_tagged = "";
    pages_www_tagged += "<a class='www_next' href='" + options_url( {"pagesatonce": 10} ) + "'> 10</a>, ";
    pages_www_tagged += "<a class='www_next' href='" + options_url( {"pagesatonce": 5} ) + "'> 5</a>, ";
    pages_www_tagged += "<a class='www_next' href='" + options_url( {"pagesatonce": 1} ) + "'> 1</a> - >>>";

    // Periods of time, in seconds, because Unix epoch timestamps.
    let one_day = 24 * 60 * 60;
    let one_week = one_day * 7;
    let one_year = one_day * 365.24;         // There's no reason not to account for leap years.

    let approximate_place = "Posts <a href='" + options_map.find + "'>" + options_map.find.split('/').join(' ') + "</a>";         // options_map.find as relative link. Convenient.
    let date_string = new Date( options_map.before * 1000 ).toISOString().slice( 0, 10 );
    approximate_place += " on or before <input type='date' id='on_or_before' value='" + date_string + "'>";
    // How do I associate this entry with the button so that pressing Enter triggers the button? Eh, minor detail.

    let coverage = "<span id='coverage'></span>";         // Started writing this string, then realized I can't know its value until all pages are fetched.

    let time_www_tagged = "";        // Browse forward / backward by day / week / year.
    time_www_tagged += "<a href='" + options_url( {"before": options_map.before + one_day} ) + "'><<< </a> One day";
    time_www_tagged += "<a href='" + options_url( {"before": options_map.before - one_day} ) + "'> >>></a> - ";
    time_www_tagged += "<a href='" + options_url( {"before": options_map.before + one_week} ) + "'><<< </a> One week";
    time_www_tagged += "<a href='" + options_url( {"before": options_map.before - one_week} ) + "'> >>></a> - ";
    time_www_tagged += "<a href='" + options_url( {"before": options_map.before + one_year} ) + "'><<< </a> One year";
    time_www_tagged += "<a href='" + options_url( {"before": options_map.before - one_year} ) + "'> >>></a>";

    // Change the displayed date and it'll go there. Play stupid games, win stupid prizes.
    let jump_button_code = 'window.location +=  "?before=" + parseInt( new Date( document.getElementById( "on_or_before" ).value ).getTime() / 1000 );';  
    let date_jump = "<button onclick='" + jump_button_code + "'>Go</button>";

    mydiv.innerHTML += "<center>" + www_tagged_next + "<br><br>" + pages_www_tagged + "</center><br>";  
    mydiv.innerHTML += "<center>" + approximate_place + date_jump + "<br>" + coverage + "<br>" + time_www_tagged + "</center>";
    mydiv.innerHTML += "This mode is under development and subject to change.<br><br>";
    document.getElementById("bottom_controls_div").innerHTML += "<center>" + pages_www_tagged + "<br><br>" + www_tagged_next + "</center>";  

    mydiv.innerHTML += image_size_options() + "<br><br>";
    mydiv.innerHTML += image_resolution_options() + "<br><br>";

    // Fetch first page specified by ?before=timestamp.
    let tagged_url = "" + options_map.find + "?before=" + options_map.before;         // Relative URLs are guaranteed to be same-domain, even if they're garbage.
    fetch( tagged_url, { credentials: 'include' }  ).then( r => r.text() ).then( text => {
        display_www_tagged( text, options_map.before, options_map.pagesatonce );         // ... pagesatonce gets set in the pre-amble, right? It should have a default.
         // Optionally we could check here if options_map.before == 0 and instead send max_safe_integer.
    } )
}

// Either we need a global variable for how many more pages per... page... or else I should pass a how_many_more value to this recursive function.
function display_www_tagged( content, timestamp, pages_left ) {
    // First, grab the Next link - i.e. its ?before=timestamp value.
//    let next_timestamp_index = content.lastIndexOf( '?before=' );
//    let next_timestamp = content.substring( next_timestamp_index + 8, content.indexOf( next_timestamp_index, '"' ) );         // Untested
    let next_timestamp = content.split( '?before=' ).pop().split( '"' ).shift();         // The last "?before=12345'" string on the page. Clunky but tolerable.
    next_timestamp = "" + parseInt( next_timestamp );         // Guarantee this is a string of a number. (NaN "works.") Pages past the end may return nonsense.
    if( pages_left > 1 ) {         // If we're displaying more pages then fetch that and recurse.
        let tagged_url = "" + options_map.find + "?before=" + next_timestamp;         // Relative URLs are guaranteed to be same-domain, even if they're garbage.
//        console.log( tagged_url );
        fetch( tagged_url, { credentials: 'include' }  ).then( r => r.text() ).then( text => {
            display_www_tagged( text, next_timestamp, pages_left - 1 );
        } )
    } else {         // Otherwise put that timestamp in our constructed Next link(s).
        // I guess... get HTMLcollection of elements for "next" links, and change each one.
        // Downside: links will only change once the last page is fetched. We could tack on a ?before for every fetch, but it would get silly. Right?
        let next_links = Array.from( document.getElementsByClassName( 'www_next' ) );         // I'm not dealing with a live object unless I have to.
        for( link of next_links ) { link.href += "?before=" + next_timestamp; }

        // Oh right, and update the header to guesstimate what span of time we're looking at.
        let coverage = document.getElementById( 'coverage' );
        coverage.innerHTML += "Displaying ";
        if( is_first_page ) { coverage.innerHTML += "the most recent "; }         // Condition is no longer sensible, but it's a good placeholder.
        // We can safely treat ?before as the initial timestamp. Perfect accuracy is not important.
        let time_covered = Math.abs( options_map.before - next_timestamp );         // Absolute so I don't care if I have it backwards.
        if( time_covered > 48 * 60 * 60 ) { coverage.innerHTML += parseInt( time_covered / (24*60*60) ) + " days of posts"; }         // Over two days? Display days.
        else if( time_covered > 2 * 60 * 60 ) { coverage.innerHTML += parseInt( time_covered / (60*60) ) + " hours of posts"; }         // Over two hours? Display hours.
        else if( time_covered > 2 * 60 ) { coverage.innerHTML += parseInt( time_covered / 60 ) + " minutes of posts"; }         // Over two minutes? Display minutes.
        else { coverage.innerHTML += " several seconds of posts"; }         // Otherwise just say it's a damn short time.
        if( time_covered == 0 ) { coverage.innerHTML = "Displaying the first available posts"; }         // Last page, earlier posts. No "next" page.
    }

    // Insert div for this timestamp's page.
    let new_div = document.createElement( 'span' );         // Span, because divs cause line breaks. Whoops.
    new_div.id = "" + timestamp;
    let target_node = document.getElementById( 'bottom_controls_div' );
    target_node.parentNode.insertBefore( new_div, target_node );         // Insert each page before the footer.
    let div_html = "";

    // Separate page HTML by posts.
    // At least the "li" elements aren't nested, so I can terminate the last one on "</li>". Or... all of them.
    let posts = content.split( '<li class="post_container"' );  
    posts.shift();
    posts.push( posts.pop().split( '</li>' )[0] );         // Terminate last element at </li>. Again, not great code, but clunk clunk clunk get it done.

    // For each post:
    for( post of posts ) {
        // Extract images from each post.
        let links = links_from_page( post );
        links = links.map( image_standardizer );         // This goes before grabbing the permalink because /post URLs do get standardized. No &media guff.
        let permalink = links.filter( s => s.indexOf( '.tumblr.com/post' ) > 0 )[0];         // This has to go before de-duping, or posts linking to posts can leave permalinks blank.
        links = links.filter( novelty_filter );
        links = links.filter( tumblr_blacklist_filter );
//        document.body.innerHTML += links.join( "<br>" ) + "<br><br>";         // Debug

        // Separate the images.
        let images = links.filter( s => s.indexOf( 'media.tumblr.com' ) > 0 );         // Note: this will exclude external images, e.g. embedded Twitter stuff.

        // If this post has images:
        if( images.length > 0 ) {             // Build HTML xor insert div for each post, to display images.
            // Get /post URL, including blog name etc.
            //let permalink = links.filter( s => s.indexOf( '.tumblr.com/post' ) > 0 )[0];

            let post_html = "";  
            for( image of images ) {
                post_html += '<span class="container">';
                post_html += '<a target="_blank" id="' + encodeURI( image ) + '" href="' + image + '">';
                post_html += '<img onerror=\'' + error_function( image ) + '\' id="' + image + '" src="' + image + '"></a>';
                post_html += '<span class="postlink"><a target="_blank" href="' + permalink + '">Permalink</a></span></span> ';
            }
            div_html += post_html;
        }
    }

    // Insert accumulated HTML into this div.
    new_div.innerHTML = div_html;
}

// ------------------------------------ HTML-returning functions for duplication prevention ------------------------------------ //

// Return HTML for standard Previous / Next controls (<<< Previous - Next >>>)
function html_previous_next_navigation() {
    let prev_next_controls = "";  
    if( options_map.startpage > 1 ) {
        prev_next_controls += "<a href='" + options_url( "startpage", options_map.startpage - options_map.pagesatonce ) + "'><<< Previous</a> - ";
    }
    prev_next_controls += "<a href='" + options_url( "startpage", options_map.startpage + options_map.pagesatonce ) + "'>Next >>></a>";

    return prev_next_controls;
}

// Return HTML for pages-at-once versions of previous/next page navigation controls (<<<  10,  5,  1 -  1,  5,  10 >>>)
function html_page_count_navigation() {
    let prev_next_controls = "";  
    if( options_map.startpage > 1 ) {         // <<< 10, 5, 1 -
        prev_next_controls += "<<< ";
        prev_next_controls += "<a href='" + options_url( {"startpage": options_map.startpage - 1, "pagesatonce": 1} ) + "'> 1</a>, ";  
        prev_next_controls += "<a href='" + options_url( {"startpage": options_map.startpage - 5, "pagesatonce": 5} ) + "'> 5</a>, ";
        prev_next_controls += "<a href='" + options_url( {"startpage": options_map.startpage - 10, "pagesatonce": 10} ) + "'> 10</a> - ";
    }
    prev_next_controls += "<a href='" + options_url( {"startpage": options_map.startpage + options_map.pagesatonce, "pagesatonce": 10} ) + "'> 10</a>, ";
    prev_next_controls += "<a href='" + options_url( {"startpage": options_map.startpage + options_map.pagesatonce, "pagesatonce": 5} ) + "'> 5</a>, ";  
    prev_next_controls += "<a href='" + options_url( {"startpage": options_map.startpage + options_map.pagesatonce, "pagesatonce": 1} ) + "'> 1</a> - ";  
    prev_next_controls += ">>>";  

    return prev_next_controls;
}

// Return HTML for image-size options (changes via CSS or via URL parameters)
// This used to work. It still works, in the new www mode I just wrote. What the fuck do I have to do for some goddamn onclick behavior?
// "Content Security Policy: The page’s settings blocked the loading of a resource at self (“script-src https://lalilalup.tumblr.com https://assets.tumblr.com/pop/ 'nonce-OTA4NjViZmE2MzZkYTFjMjM1OGZkZGM1MzkwYWU4NTA='”)." What the fuck.
// Jesus Christ, it might be yet again because of Tumblr's tightass settings:
// https://stackoverflow.com/questions/37298608/content-security-policy-the-pages-settings-blocked-the-loading-of-a-resource
// The function this still works in is on a "not found" page. The places it will not work are /archive pages.
// Yeah, on /mobile instead of /archive it works fine. Fuck you, Tumblr.
// Jesus, that means even onError can't work.
function image_size_options() {
    var html_string = "Immediate: \t";         // Change <body> class to instantly resize images, temporarily

    html_string += "<a class='interactive' href='javascript: void(0);' onclick=\"(function(o){ document.body.className = o; })('')\">Original image sizes</a> - ";
    html_string += "<a class='interactive' href='javascript: void(0);' onclick=\"(function(o){ document.body.className = o; })('fixed-width')\">Snap columns</a> - ";
    html_string += "<a class='interactive' href='javascript: void(0);' onclick=\"(function(o){ document.body.className = o; })('fixed-height')\">Snap rows</a> - ";
    html_string += "<a class='interactive' href='javascript: void(0);' onclick=\"(function(o){ document.body.className = o; })('fit-width')\">Fit width</a> - ";
    html_string += "<a class='interactive' href='javascript: void(0);' onclick=\"(function(o){ document.body.className = o; })('fit-height')\">Fit height</a> - ";
    html_string += "<a class='interactive' href='javascript: void(0);' onclick=\"(function(o){ document.body.className = o; })('smart-fit')\">Fit both</a><br><br>";

    html_string += "Persistent: \t";         // Reload page with different image mode that will stick for previous/next pages
    html_string += "<a href=" + options_url( { thumbnails: "original" } ) + ">Original image sizes</a> - ";         // This is the CSS default, so any other value works
    html_string += "<a href=" + options_url( { thumbnails: "fixed-width" } ) + ">Snap columns</a> - ";
    html_string += "<a href=" + options_url( { thumbnails: "fixed-height" } ) + ">Snap rows</a> - ";
    html_string += "<a href=" + options_url( { thumbnails: "fit-width" } ) + ">Fit width</a> - ";
    html_string += "<a href=" + options_url( { thumbnails: "fit-height" } ) + ">Fit height</a> - ";
    html_string += "<a href=" + options_url( { thumbnails: "smart-fit" } ) + ">Fit both</a>";
    return html_string;
}

// Return HTML for links to ?maxres versions of the same page, e.g. "_raw" versus "_1280"
function image_resolution_options() {
    var html_string = "Maximum resolution: \t";
    html_string += "<a href=" + options_url( { maxres: "raw" } ) + ">Raw</a> - ";         // I'm not 100% sure "_raw" works anymore, but the error function handles it, so whatever.
    html_string += "<a href=" + options_url( { maxres: "1280" } ) + ">1280</a> - ";  
    html_string += "<a href=" + options_url( { maxres: "500" } ) + ">500</a> - ";  
    html_string += "<a href=" + options_url( { maxres: "400" } ) + ">400</a> - ";  
    html_string += "<a href=" + options_url( { maxres: "250" } ) + ">250</a> - ";  
    html_string += "<a href=" + options_url( { maxres: "100" } ) + ">100</a>";  
    return html_string;
}

// Return links to other parts of Eza's Tumblr Scrape functionality, possibly excluding whatever you're currently doing
// Switch to full-size images - Toggle image size - Show one page at once - Scrape whole Tumblr - (Experimental fetch-every-post image browser)
// This mode is under development and subject to change. - Return to original image browser
function html_ezastumblrscrape_options() {
    let html_string = "";

    // "You are browsing" text? Tell people where they are and what they're looking at.
    html_string += "<a href='" + options_url( { scrapemode: "scrapewholesite" } ) + "'>Scrape whole Tumblr</a> - ";
    html_string += "<a href='" + options_url( { scrapemode: "pagebrowser" } ) + "'>Browse images</a> - ";         // Default mode; so any value works
    html_string += "<a href='" + options_url( { scrapemode: "everypost" } ) + "'>(Experimental fetch-every-post image browser)</a> ";

    return html_string;
}

function error_function( url ) {
    // This clunky <img onError> function looks for a lower-res image if the high-res version doesn't exist.
    // Surprisingly, this does still matter. E.g. http://66.media.tumblr.com/ba99a55896a14a2e083cec076f159956/tumblr_inline_nyuc77wUR01ryfvr9_500.gif
    // This might mismatch _100 images and _250 links because of that self-erasing clause... but it's super rare, so meh.
    let on_error = 'if(this.src.indexOf("_raw")>0){this.src=this.src.replace("_raw","_1280").replace("//media","//66.media");}';        // Swap _raw for 1280, add CDN number
    on_error += 'else if(this.src.indexOf("_1280")>0){this.src=this.src.replace("_1280","_500");}';        // Swap 1280 for 500
    on_error += 'else if(this.src.indexOf("_500")>0){this.src=this.src.replace("_500","_400");}';        // Or swap 500 for 400
    on_error += 'else if(this.src.indexOf("_400")>0){this.src=this.src.replace("_400","_250");}';        // Or swap 400 for 250
    on_error += 'else{this.src=this.src.replace("_250","_100");this.onerror=null;}';                            // Or swap 250 for 100, then give up
    on_error += 'document.getElementById("' + encodeURI( url ) + '").href=this.src;';         // Link the image to itself, regardless of size

// 2020: This has to get more complicated, or at least more verbose, to support shitty new image URLs.
// https://66.media.tumblr.com/eb7d40a8683e623f173f81fc253056dc/e4277131a4c174c7-a5/s1280x1920/5b3c54b53a09f91b08f9af7fb88e30a253f3c5db.jpg
//'s400x600'
//'s500x750'
//'s640x960'
//'s1280x1900'
// 's2048x3072'
// This has to go in Image Glutton, because Tumblr only ever gets worse

    // Start over.
//    on_error = 'this.src = this.src.replace( "_250", "_100" ); ';         // Unconditional, reverse ladder pattern. Don't Google that. I just made it up.
    on_error = "let oldres = [ '_100', '_250', '_400', '_500', '_1280' ]; ";         // Inverted quotes, Eh.
    on_error += "let newres = [ 's400x600', 's500x750', 's640x960', 's1280x1920' ];";     // Should probably include slashes. Rare collisions.
//    on_error += "for( let i = old.length-1; i > 1; i-- ) { this.src.replace( old[i], old[i-1] ); } ";         // 1280 -> 500, 500 -> 400... shit.
    on_error += "for( let i = 1; i < oldres.length; i++ ) { this.src = this.src.replace( oldres[i+1], oldres[i] ); } "; // 250 -> 100, 400 -> 250, etc. One step per error.
    on_error += "for( let i = 1; i < newres.length; i++ ) { this.src = this.src.replace( newres[i+1], newres[i] ); } ";
    on_error += 'document.getElementById("' + encodeURI( url ) + '").href=this.src;';         // Original quotes - be cautious when editing

// God dammit. The links work, but the embedded images don't.
// https://66.media.tumblr.com/eb7d40a8683e623f173f81fc253056dc/e4277131a4c174c7-a5/s1280x1920/ba0f0dd5d5e76726639782f57c4b732f156a5219.jpg
// https://66.media.tumblr.com/eb7d40a8683e623f173f81fc253056dc/e4277131a4c174c7-a5/s1280x1920/5b3c54b53a09f91b08f9af7fb88e30a253f3c5db.jpg

/*
x = 'https://66.media.tumblr.com/eb7d40a8683e623f173f81fc253056dc/e4277131a4c174c7-a5/s1280x1920/44b457df0d9826135b062563cd802afdfe496888.jpg'
newres = [ 's400x600', 's500x750', 's640x960', 's1280x1920' ];
for( let i = 1; i < newres.length; i++ ) { this.src.replace( newres[i+1], newres[i] ); }
*/

    return on_error;
}

// ------------------------------------ Universal page-scraping function (and other helper functions) ------------------------------------ //

// Add URLs from a 'blank' page to page_dupe_hash (without just calling soft_scrape_page_promise and ignoring its results)
function exclude_content_example( url ) {
    fetch( url, { credentials: 'include' } ).then( r => r.text() ).then( text => {
        let links = links_from_page( text );
        links = links.filter( novelty_filter );         // Novelty filter twice, because image_standardizer munges some /post URLs
        links = links.map( image_standardizer );
        links = links.filter( novelty_filter );
    } )
    // No return value
}

// Spaghetti to reduce redundancy: given a page's text, return a list of URLs.
function links_from_page( html_copy ) {
    // Cut off the page at the "More you might like" / "Related posts" footer, on themes that have one
    html_copy = html_copy.split( '="related-posts' ).shift();

    let http_array = html_copy.split( /['="']http/ );         // Regex split on anything that looks like a source or href declaration
    http_array.shift();         // Ditch first element, which is just <html><body> etc.
    http_array = http_array.map( s => {         // Theoretically parallel .map instead of maybe-linear .forEach or low-level for() loop
        if( s.indexOf( "&" ) > -1 ) { s = htmlDecode( s ); }         // Yes a fucking &quot should match a goddamn regex for terminating on quotes!
        s = s.split( /['<>"']/ )[0];         // Terminate each element (split on any terminator, take first subelement)
        s = s.replace( /\\/g, '' );         // Remove escaping backslashes (e.g. http\/\/ -> http//)
        if( s.indexOf( "%3A%2F%2F" ) > -1 ) { s = decodeURIComponent( s ); }         // What is with all the http%3A%2F%2F URLs?
//        s = s.split( '&quot;' )[0];         // Yes these count as doublequotes you stupid broken scripting language.
        return "http" + s;         // Oh yeah, add http back in (regex eats it)
    } )        // http_array now contains an array of strings that should be URLs

    let post_array = html_copy.split( /['="']\/post/ );         // Regex split on anything that defines looks similar to a src="/post" link
    post_array.shift();         // Ditch first element, which is just <html><body> etc.
    post_array = post_array.map( s => {         // Theoretically parallel .map instead of maybe-linear .forEach or low-level for() loop
        s = s.split( /['<>"']/ )[0];         // Terminate each element (split on any terminator, take first subelement)
        return window.location.protocol + "//" + window.location.hostname + "/post" + s;         // Oh yeah, add /post back in (regex eats it)
    } )        // post_array now contains an array of strings that should be photoset URLs

    http_array = http_array.concat( post_array );         // Photosets are out of order again. Blar.

    return http_array;
}

// Filter: Return false for typical Tumblr nonsense (JS, avatars, RSS, etc.)
function tumblr_blacklist_filter( url ) {
    if( url.indexOf( "/reblog/" ) > 0 ||
        url.indexOf( "/tagged/" ) > 0 ||         // Might get removed so the script can track and report tag use. Stupid art tags like 'my-draws' or 'art-poop' are a pain to find.
        url.indexOf( ".tumblr.com/avatar_" ) > 0  ||
        url.indexOf( ".tumblr.com/image/" ) > 0  ||
        url.indexOf( ".tumblr.com/rss" ) > 0   ||
        url.indexOf( "srvcs.tumblr.com" ) > 0  ||
        url.indexOf( "assets.tumblr.com" ) > 0  ||
        url.indexOf( "schema.org" ) > 0  ||
        url.indexOf( ".js" ) > 0  ||
        url.indexOf( ".css" ) > 0  ||
        url.indexOf( "twitter.com/intent" ) > 0  ||          // Weirdly common now
        url.indexOf( "tmblr.co/" ) > 0  ||
//https://66.media.tumblr.com/dea691ec31c9f719dd9b057d0c2be8c3/a533a91e352b4ac7-29/s16x16u_c1/f1781cbe6a6eb7417aa6c97e4286d46372e5ba37.jpg
        url.indexOf( "s16x16u" ) > 0 ||         // Avatars
        url.indexOf( "s64x64u" ) > 0 ||         // Avatars  
//https://66.media.tumblr.com/49fac1010ada367bcaee721ea49d0de5/3ddc8ebad67ae55a-ca/s64x64u_c1/592c805c7ce2c44cd389421697e0360b83d89f37.jpg
        url.indexOf( "u_c1/" ) > 0 ||         // Avatars
// https://66.media.tumblr.com/a4fe5011f9e07f95588c789128b60dca/603e412a60dc5227-4a/s64x64u_c1_f1/7b50fe887c756759973d442a89ef86ab1359f6e5.gif
        url.indexOf( "ezastumblrscrape" ) > 0 )         // Somehow this script is running on pages being fetched, inserting a link. Okay. Sure.
    { return false } else { return true }
}

// Return standard canonical URL for various resizes of Tumblr images - size of _1280, single CDN
// 10/14 - ?usesmall seems to miss the CDN sometimes?
    // e.g. http://mooseman-draws.tumblr.com/archive?startpage=1?pagesatonce=5?thumbnails?ezastumblrscrape?scrapemode=everypost?lastpage=37?usesmall
    // https://66.media.tumblr.com/d970fff86185d6a51904e0047de6e764/tumblr_ookdvk7foy1tf83r7o1_400.png sometimes redirects to 78.media and _raw. What?
    // Oh, probably not my script. I fucked with the Tumblr redirect script I use, but didn't handle the lack of CDN in _raw sizes.
// 2020:  tumblr scrape:
    // https://66.media.tumblr.com/b1515c45637955e1e52ec213944db662/08f2b2e47bbce703-70/s400x600/9077891dda98f127c040bd77581014ce4019fe75.gifv
        // obviously can go to .gif, but that .gif saves as tumblr_b1515c45637955e1e52ec213944db662_9077891d_400.gif.
        // Also, bumping up to /s500x750 works, so I can probably still slam everything to maximum size via 'canonical' urls.
function image_standardizer( url ) {
    // Some lower-size images are automatically resized. We'll change the URL to the maximum size just in case, and Tumblr will provide the highest resolution.
    // Replace all resizes with _1280 versions. Nearly all _1280 URLs resolve to highest-resolution versions now, so we don't need to e.g. handle GIFs separately.
    // Oh hey, Tumblr now has _raw for a no-bullshit as-large-as-possible setting.
    // _raw only works without the CDN - so //media.tumblr yes, but //66.media.tumblr no. This complicates things.
    // Does //media and _raw always work? No, of course not. So we still need on_error.
//    url = url.replace( "_540.", "_1280." ).replace( "_500.", "_1280." ).replace( "_400.", "_1280." ).replace( "_250.", "_1280." ).replace( "_100.", "_1280." );  
    let maxres = "1280";         // It is increasingly unlikely that _raw still works. Reconsider CDN handling if that's the case.
    if( options_map.maxres ) { maxres = options_map.maxres }         // If it's set, use it. Should be _100, _250, whatever. ?usesmall should set it to _400. ?notraw, _1280.
    maxres = "_" + maxres + ".";         // Keep the URL options clean: "400" instead of "_400." etc.
    url = url.replace( "_raw", maxres ).replace( "_1280.", maxres ).replace( "_640.", maxres ).replace( "_540.", maxres )
        .replace( "_500.", maxres ).replace( "_400.", maxres ).replace( "_250.", maxres ).replace( "_100.", maxres );  

    // henrythehangman.tumblr.com has doubled images from /image posts in ?scrapemode=everypost. Lots of _1280.jpg?.jpg nonsense.
    // Is that typical for tumblrs with this theme? It's one of those annoying magnifying-glass-on-hover deals. If it's just that one weird fetish site, remove this later.
    url = url.split('?')[0];         // Ditch anything past the first question mark, if one exists
    url = url.split('&')[0];         // Ditch anything past the first ampersand, if one exists - e.g. speikobrarote.tumblr.com
    if( url.indexOf( 'tumblr.com' ) > 0 ) { url = url.split( ' ' )[0]; }         // Ditch anything past a trailing space, if one exists - e.g. cinnasmut.tumblr.com

    // Standardize media subdomain / CDN subsubdomain, to prevent duplicates and fix _1280 vs _raw complications.
    if( url.indexOf( '.media.tumblr.com/' ) > 0 ) {
        let url_parts = url.split( '/' )
        url_parts[2] = '66.media.tumblr.com';          // This came first. Then //media.tumblr.com worked, even for _raw. Then _raw went away. Now it needs a CDN# again. Bluh.
//        url_parts[2] = 'media.tumblr.com';             // 2014: write a thing. 2016: comment out old thing, write new thing. 2018: uncomment old thing, comment new thing. This script.
        url = url_parts.join( '/' ).replace( 'http:', 'https:' );

        /*             // Doesn't work - URLs resolve to HTML when clicked, but don't embed as images. Fuck this website.
        // I need some other method for recognizing duplicates - the initial part of the URL is the same.
        // Can HTML5 / CSS suppress certain elements if another element is present?
            // E.g. #abcd1234#640 is display:none if #abcd1234#1280 exists.
            // https://support.awesome-table.com/hc/en-us/articles/115001399529-Use-CSS-to-change-the-style-of-each-row-depending-on-the-content
            // The :empty pseudoselector works like :hover. And you can condition it on attributes, like .picture[src=""]:empty.
            // The :empty + otherSelector{} syntax is weird, but it's CSS, so of course it's weird.
            // Here we'd... generate a style element? Probably just insert a <style> block in innerHTML, honestly. Is inline an option?
            // http://rafaelservantez.com/writings_tutorials_web_css_cond.html
            // Ech, + requires immediate adjacency. ~ selects within siblings, but only siblings "after" the first element.

        // Late 2020: shitty new URLs don't contain _tumblr.
        if( url.indexOf( '_tumblr' ) < 0 ) {         // Should be !String.match, but Christ, one problem at a time.
            let othermax = 's1280x1920';
            url = url.replace( 's400x600', othermax ).replace( 's500x750', othermax ).replace( 's640x960', othermax );
//'s400x600'
//'s500x750'
//'s640x960'
//'s1280x1920'
        }
        */

    }
/*        // ?notraw and ?usesmall are deprecated. Use ?maxres=1280 or ?maxres=400 instead.
    // Change back to _1280 & CDN for ?scrapewholesite (which does no testing). _raw is unreliable.
    if( options_map.scrapemode == 'scrapewholesite' || options_map.notraw ) {
        url = url.replace( "_raw.", "_1280." ).replace( '//media', '//66.media' );
    }
    // Change to something smaller for quick browsing, like _500 or _250
    // https://78.media.tumblr.com/166565b897f228352069b290067215c0/tumblr_oozoucFu0O1v1bsoxo2_raw.jpg etc don't work. What?
    if( options_map.scrapemode != 'scrapewholesite' && options_map.usesmall ) {         // Ignore this on scrapewholesite; that'd be a dumb side effect.
        url = url.replace( "_raw.", "_400." ).replace( "_1280.", "_400." ).replace( '//media', '//66.media' );
    }
*/

    return url;
}

// Remove duplicates from an array (from an iterable?) - returns de-duped array
// Credit to http://stackoverflow.com/questions/9229645/remove-duplicates-from-javascript-array for hash-based string method
function remove_duplicates( list ) {
    let seen = {};
    list = list.filter( function( item ) {
        return seen.hasOwnProperty( item ) ? false : ( seen[ item ] = true );
    } );
    return list;
}

// Filter: Return true ONCE for any given string.
// Global duplicate remover - return false for items found in page_dupe_hash, otherwise add new items to it and return true
// Now also counts instances of each non-unique argument
function novelty_filter( url ) {
    // return page_dupe_hash.hasOwnProperty( url ) ? false : ( page_dupe_hash[ url ] = true );
//    console.log( page_dupe_hash );         // DEBUG
    url = url.toLowerCase();         // Debug-ish, mostly for "tag overview." URLs can be case-sensitive but collisions will be rare. "Not all images are guaranteed to appear."
    if( page_dupe_hash.hasOwnProperty( url ) ) {
        page_dupe_hash[ url ] += 1;
        return false;
    } else {
        page_dupe_hash[ url ] = 1;
        return true;
    }
}

// Filter: Return true for any Tumblr /tagged URL.
// This is used separately from the other filters. Those go X=X.filter( remove stuff ), X=X.filter( remove other stuff ). This should run first, like Y=X.filter( return_tags ).
function return_tags( url ) {
//    return url.indexOf( '/tagged' ) > 0;         // 'if( condition ) { return true } else { return false }' === return condition.
    if( url.indexOf( '/tagged' ) > 0 ) { return true; } else { return false; }
}

// Viewing a bare image, redirect to largest available image size.
// // e.g. https://66.media.tumblr.com/d020ac15b0e04ff9381f246ed08c9f05/tumblr_o2lok9yf8O1ub76b5o1_1280.jpg
// This is a sloppy knockoff of Tumblr Image Size 1.1, because that script doesn't affect //media.tumblr.com URLs.
// Also, this is a distinct mode, not a helper function. Maybe just move it up to the start?
function maximize_image_size() {
    if( window.location.href.indexOf( "_1280." ) > -1 ) { return false; }         // If it's already max-size, die.
    if( window.location.href.indexOf( "_raw." ) > -1 ) { return false; }         // If it's already max-size, die.
    // Nope, still broken. E.g. https://78.media.tumblr.com/tumblr_mequmpAxgp1r9tb2u.gif
    // Needs a positive test for all the replacements... or a check if this URL is different from the changed URL.

    // This should probably use image_standardizer to avoid duplicate code.
    let replacement = image_standardizer( window.location.href );
    if( window.location.href != replacement ) { window.location.href = replacement; }
/*
    let maxres = "_1280.";
//    maxres = "_" + maxres + ".";         // Keep the URL options clean: "400" instead of "_400." etc.
    url = window.location.href;
    url = url.replace( "_1280.", maxres ).replace( "_540.", maxres ).replace( "_500.", maxres ).replace( "_400.", maxres ).replace( "_250.", maxres ).replace( "_100.", maxres );  
    if( window.location.href != url ) { window.location.href = url; }
*/
}

// Decode entity references.
// This is officially the stupidest polyfill I've ever used. How is there an entire class of standard escaped text with NO standard decoder in Javascript?
// Copied straight from https://stackoverflow.com/questions/1912501/unescape-html-entities-in-javascript because decency was not an option.
function htmlDecode(input) {
  return new DOMParser().parseFromString(input, "text/html").documentElement.textContent;
}

// Convert fetch()'d URLs into local URLs. Offsite URLs will 404 instead of triggering CORS as an unhandled error. This language.
// Hmm. This works, but the test case I thought I had worked anyway (with plain fetches) after several refreshes.
// Currently not used anywhere - needs further testing.
function safe_fetch(  ){
//    args[0] = args[0];         // Editing TBD
//    var video_post = window.location.protocol + "//" + subdomain[4] + ".tumblr.com/post/" + subdomain[5] + "/";
//    let local_root = window.location.protocol + "//" + window.location.host + "/";
//    arguments[0] = arguments[0];         // Editing TBD - arguments is the argv for JS.
    arguments[0] = '/' + arguments[0].split( '/' ).slice( 3 ).join( '/' );
    return fetch( ... arguments );         // Straightforward. If this returns a thing that returns a promise, safe_fetch.then() -should- "just work."
}

// Given the bare HTML of a Tumblr page, return an array of Promises for image/video/link URLs
function soft_scrape_page_promise( html_copy ) {
    // Linear portion:
    let http_array = links_from_page( html_copy );             // Split bare HTML into link and image sources
    http_array.filter( url => url.indexOf( '/tagged/' ) > 0 ).filter( novelty_filter );         // Track tags for statistics, before the blacklist removes them
    http_array = http_array.filter( tumblr_blacklist_filter );         // Blacklist filter for URLs - typical garbage

    function is_an_image( url ) {
        // Whitelist URLs with image file extensions or Tumblr iframe indicators
        var image_link = false;
        if( url.indexOf( ".gif" ) > 0 ) { image_link = true; }
        if( url.indexOf( ".jpg" ) > 0 ) { image_link = true; }
        if( url.indexOf( ".jpeg" ) > 0 ) { image_link = true; }
        if( url.indexOf( ".png" ) > 0 ) { image_link = true; }
        if( url.indexOf( "/photoset_iframe" ) > 0 ) { image_link = true; }
        if( url.indexOf( ".tumblr.com/video/" ) > 0 ) { image_link = true; }
        if( url.indexOf( "/audio_player_iframe/" ) > 0 ) { image_link = true; }
        return image_link;
    }

    // Separate the images
    http_array = http_array.map( url => {  
        if( is_an_image( url ) ) {         // If it's an image, get rid of any Tumblr variability about resolution or CDNs, to avoid duplicates with nonmatching URLs
            return image_standardizer( url );
        } else {         // Else if not an image
            if( url.indexOf( window.location.host ) > 0 ) { url += "#local" } else { url += "#offsite" }         // Mark in-domain vs. out-of-domain URLs.
            if( options_map.imagesonly ) { return ""; }             // ?imagesonly to skip links on ?scrapewholesite
            return url + "#link";
        }
    } )
    .filter( n => {         // Remove all empty strings, where "empty" can involve a lot of #gratuitous #tags.  
        if( n.split("#")[0] === "" ) { return false } else { return true }
    } );

    http_array = remove_duplicates( http_array );         // Remove duplicates within the list
    http_array = http_array.filter( novelty_filter );             // Remove duplicates throughout the page
            // Should this be skipped on scrapewholesite? Might be slowing things down.

    // Async portion:
    // Return promise that resolves to list of URLs, including fetched videos and photoset sub-images
    return Promise.all( http_array.map( s => {
        if( s.indexOf( '/photoset_iframe' ) > 0 ) {         // If this URL is a photoset, return a promise for an array of URLs
            return fetch( s, { credentials: 'include' }  ).then( r => r.text() ).then( text => {         // Fetch URL, get body text from response
                var photos = text.split( 'href="' );         // Isolate photoset elements from href= declarations
                photos.shift();         // Get rid of first element because it's everything before the first "href"
                photos = photos.map( p => p.split( '"' )[0] + "#photoset" );         // Tag all photoset images as such, just because
                photos[0] += "#" + s;         // Tag first image in set with photoset URL so browse mode can link to it
                return photos;
            } )
        }
        else if ( s.indexOf( '.tumblr.com/video/' ) > 0 ) {         // Else if this URL is an embedded video, return a Tumblr-standard URL for the bare video file
            var subdomain = s.split( '/' );         // E.g. https://www.tumblr.com/video/examplename/123456/500/ -> https,,www.tumblr.com,video,examplename,123456,500
            var video_post = window.location.protocol + "//" + subdomain[4] + ".tumblr.com/post/" + subdomain[5] + "/";
                // e.g. http://examplename.tumblr.com/post/123456/ - note window.location.protocol vs. subdomain[0], maintaining http/https locally

            return fetch( video_post, { credentials: 'include' } ).then( r => r.text() ).then( text => {
                if( text.indexOf( 'og:image' ) > 0 ) {             // property="og:image" content="http://67.media.tumblr.com/tumblr_123456_frame1.jpg" --> tumblr_123456_frame1.jpg
                    var video_name = text.split( 'og:image' )[1].split( 'media.tumblr.com' )[1].split( '"' )[0].split( '/' ).pop();
                } else if( text.indexOf( 'poster=' ) > 0 ) {         // poster='https://31.media.tumblr.com/tumblr_nuzyxqeJNh1rjoppl_frame1.jpg'
                    var video_name = text.split( "poster='" )[1].split( 'media.tumblr.com' )[1].split( "'" )[0].split( '/' ).pop();         // Bandaid solution. Tumblr just sucks.
                } else {
                    return video_post + '#video';         // Current methods miss the whole page if these splits miss, so fuck it, just return -something.-
                }

                // tumblr_abcdef12345_frame1.jpg -> tumblr_abcdef12345.mp4
                video_name = "tumblr_" + video_name.split( '_' )[1] + ".mp4#video";
                video_name = "https://vt.tumblr.com/" + video_name;         // Standard Tumblr-wide video server

                return video_name;         // Should be e.g. https://vt.tumblr.com/tumblr_abcdef12345.mp4
            } )
        }
        else if ( s.indexOf( "/audio_player_iframe/" ) > 0 ) {         // Else if this URL is an embedded audio file, return... well not a standard URL perhaps, but an URL.
            // How the fuck do I download audio? Video works-ish. Audio is not well-supported.
            // http://articulatelydecomposed.tumblr.com/post/176171225450/you-know-i-had-to-do-it-the-new-friendsim-had-a
            // Ctrl+F "plays". Points to:
            // http://articulatelydecomposed.tumblr.com/post/176171225450/audio_player_iframe/articulatelydecomposed/tumblr_pcaffm6o6H1rc8keu?audio_file=https%3A%2F%2Fwww.tumblr.com%2Faudio_file%2Farticulatelydecomposed%2F176171225450%2Ftumblr_pcaffm6o6H1rc8keu&color=white&simple=1
            // Still no bare .mp3 link in that iframe.
            // data-stream-url="https://www.tumblr.com/audio_file/articulatelydecomposed/176171225450/tumblr_pcaffm6o6H1rc8keu" ?
            // Indeed. Actually that might be in the iframe link. What's that function for decoding URIs?
            // Wait, the actual file resolves to https://a.tumblr.com/tumblr_pcaffm6o6H1rc8keuo1.mp3 - this is trivial.
//            let audio_name = s.split( '/' ).pop();         // Ignore text before last slash.
//            audio_name = audio_name.split( '?' ).shift();         // Ignore text after a question mark, if there is one.
            // audio_name should now look something like 'tumblr_12345abdce'.
//            return 'https://a.tumblr.com/' + audio_name + '1.mp3#FUCK';         // Standard tumblr-wide video server. Hopefully.

            // Inconsistent.
            // e.g. http://articulatelydecomposed.tumblr.com/post/176307067285/mintchocolatechimp-written-by-reddit-user shows
            // https://a.tumblr.com/tumblr_pce3snfthB1ufch4go1.mp3#offsite#link which works, but also
            // https://a.tumblr.com/tumblr_pce3snfthB1ufch4go1.mp3&color=white&simple=1#offsite#link which doesn't and
            // https://a.tumblr.com/tumblr_pce3snfthB1ufch4g1.mp3 which also doesn't.
            // ... both of the 'go1' links are present even without this iframe-based code, because that audio has a 'download' link.

            // Yeah, so much for the simple answer. Fetch. No URL processing seems necessary - 's' is already on this domain.
            return fetch( s, { credentials: 'include' } ).then( r => r.text() ).then( text => {
                // data-stream-url="https://a.tumblr.com/tumblr_pce3snfthB1ufch4go1.mp3"
                let data_url = text.split( 'data-stream-url="' )[1];         // Drop everything before the file declaration.
                data_url = data_url.split( '"' )[0];         // Drop everything after the doublequote. Probably not efficient, but fuck regexes.
                return data_url + "#audio";
            } )
            // Alright, well now it sort of works, but sometimes it returns e.g.
            // https://www.tumblr.com/audio_file/articulatelydecomposed/176010754365/tumblr_pc1pq1TsD31rc8keu#FRIG which resolves to
            // https://a.tumblr.com/tumblr_pc1pq1TsD31rc8keuo1.mp3#FRIG
            // Huh. That -is- the correctly-identified "data-stream-url" in some iframes. Shit.
            // This is set up to handle multiple return values, right? For photosets? So I -could- return the correct URL and some guesses.
                // But at that point - why not just guess from the iframe URL? +1.mp3 and also +o1.mp3.
                // Can't just make up a username or post number for the /audio_file sort of URL.
        }
        return Promise.resolve( [s] );         // Else if this URL is singular, return a single element... resolved as a promise for Promise.all, in an array for Array.concat. Whee.
    } ) )
    .then( nested_array => {         // Given the Promise.all'd array of resolved URLs and URL-arrays
        return [].concat.apply( [], nested_array );         // Concatenate array of arrays - apply turns array into comma-separated list, concat turns CSL of arrays into a single array
    } )
}

// Returns a URL with all the options_map options in ?key=value format - optionally allowing changes to options in the returned URL
// Valid uses:
// options_url()     ->     all current settings, no changes
// options_url( "name", number )     ->     ?name=number
// options_url( "name", true )         ->     ?name
// options_url( {name:number} )     ->     ?name=number
// options_url( {name:number, other:true} )     ->     ?name=number?other
// Note that simply passing "name" will remove ?name, not add it, because the value will evaluate false. I should probably change this? Eh, { key } without :value causes errors.
function options_url( key, value ) {
    var copy_map = new Object();
    for( var i in options_map ) { copy_map[ i ] = options_map[ i ]; }  
    // In any sensible language, this would read "copy_map = object_map." Javascript genuinely does not know how to copy objects. Fuck's sake.

    if( typeof key === 'string' ) {         // the parameters are optional. just calling options_url() will return e.g. example.tumblr.com/archive?ezastumblrscrape?startpage=1
        if( !value ) { value = false; }         // if there's no value then use false
        copy_map[ key ] = value;         // change this key, so we can e.g. link to example.tumblr.com/archive?ezastumblrscrape?startpage=2
    }

    else if( typeof key === 'object' ) {         // If we're passed a hashmap
        for( var i in key ) {
            if( ! key[ i ] ) { key[ i ] = false; }         // Turn any false evaluation into an explicit boolean - this might not be necessary
            copy_map[ i ] = key[ i ];         // Press key-object values onto copy_map-object values
        }
    }

    // Construct URL from options
    var base_site = window.location.href.substring( 0, window.location.href.indexOf( "?" ) );         // should include /archive, but if not, it still works on most pages
    for( var k in copy_map ) {         // JS maps are weird. We're actually setting attributes of a generic object. So map[ "thumbnails" ] is the same as map.thumbnails.
        if( copy_map[ k ] ) {         // Unless the value is False, print a ?key=value pair.
            base_site += "?" + k;
            if( copy_map[ k ] !== true ) { base_site += "=" + copy_map[ k ]; }          // If the value is boolean True, just print the value as a flag.
        }
    }
    return base_site;
}

```

```
