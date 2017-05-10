# Date

Let us first take a look at how time is done in Red. 

(Warning still unstructured content ahead)

Time is inside 'now function.

In the runtime/natives.reds there is the function now* declared inside the native context

    now*: func [
    	check?	[logic!]
    	year	[integer!]
    	month	[integer!]
    	day		[integer!]
    	time	[integer!]
    	zone	[integer!]
    	date	[integer!]
    	weekday	[integer!]
    	yearday	[integer!]
    	precise	[integer!]
    	utc		[integer!]
    	/local
    		dt	[red-date!]
    ][
    	#typecheck [now year month day time zone date weekday yearday precise utc]
    	if time = -1 [--NOT_IMPLEMENTED--]
    	dt: as red-date! stack/arguments
    	dt/header: TYPE_TIME
    	dt/time: platform/get-time utc >= 0 precise >= 0
    ]

Let's first analyse how this works.

We see it is a 'func' function, all variables are declared

First done here is a typecheck, #typecheck is a Red/System compiler directive. 
Its definition is in system/compiler.r

	comp-directive: has [body][
		switch/default pc/1 [
			#import    [process-import  pc/2  pc: skip pc 2]
			#export    [process-export  pc/2  pc: skip pc 2]
			#syscall   [process-syscall pc/2  pc: skip pc 2]
			#call	   [process-call  pc]
			#get	   [process-get	  pc]
			#in	   [process-in	  pc]
			#typecheck [process-check pc] ;-- internal compiler directive
			#enum	   [process-enum pc/2 pc/3 pc: skip pc 3]
			#verbose   [set-verbose-level pc/2 pc: skip pc 2 none]
			#u16	   [process-u16 	  pc]
			#user-code [user-code?: not user-code? pc: next pc]
			#build-date[change pc mold now]
			#script	   [	          ;-- internal compiler directive
				unless pc/2 = 'in-memory [
					compiler/script: secure-clean-path pc/2	
                                             ;-- set the origin of following code
				]
				pc: skip pc 2
				none
			]
		][
			throw-error ["unknown directive" pc/1]
		]
	]

This in turn uses function process-check

	process-check: func [code [block!] /local checks][
		unless job/red-pass? [	;-- when Red runtime is included in a R/S app
			pc: skip pc 2		;-- just ignore directive
			return none
		]
		checks: red/process-typecheck-directive code/2  ; (- 1 -)
		remove/part pc 2                                ; (- 2 -)
		if checks [insert pc checks]                    ; (- 3 -)
		none				;-- do not return an expression to compile
	]

pc, the program counter(?), was passed to process-check and here it is now called "code". In code/2 there is now the block [now year month day time zone date weekday yearday precise utc]

In the red context (this is the Red compiler context here) the function process-typecheck-directive is called on line  (- 1 -)
in compiler.r (the red compiler)

    process-typecheck-directive: func [spec [word! block!] /local name res pos refs][
    	name: either block? spec [spec/1][spec]
    	if pos: select [			;-- words protected from macro replacement
    		-unless-	unless
    		-forever-	forever
    		-does-		does
    		-prin-		prin
    		-positive?-	positive?
    		-negative?-	negative?
    		-max-		max
    		-min-		min
    		-zero?-     zero?
    	] name [
    		name: pos
    	]
    	res: select native-ts name
        ;	
    	if all [res block? spec][
    		refs: functions/:name/4
    		spec: next spec
    		parse res/3 [			;-- rewrite checks for optional args
    			some [
    				pos: 'type-check-alt (
    					if tail? spec [throw-error [
                                     "missing values in #typecheck block:" spec]]
    					pos/1: 'type-check-opt
    					pos/2: pick spec select refs 
                                                    to refinement! next form pos/2
    					remove at pos 8
    					new-line pos yes
    				) 2 skip
    				| skip
    			]
    		]
    	]
    	res
    ]

Now the block [now year month day time zone date weekday yearday precise utc] was input in this function and so 'name is set to spec/1 so to 'now
What is native-ts?

    native-ts:	   make block! 200 ;-- prepared native! typesets: [name [<ts-list>] ...]

It was filled in 

    prepare-typesets: func [name [word!] spec [block!] /local list cnt arg expr][
    	list: insert make block! 10 [0 0x0]	;-- insert fake debug header info
    	cnt: 0
    	;	
    	parse spec [
    		any [
    			set arg [word! | lit-word! | get-word!] (
    				append list compose [
    					(emit-type-checking/native arg spec)
    					(cnt)
    					stack/arguments
    				]
    				new-line back tail list off
    				insert-lf either cnt > 0 [
    					expr: to paren! compose [stack/arguments + (cnt)]
    					expr: insert expr [0 0x0]	
	    						;-- insert fake debug header info		
    					change/only back tail list expr
    					-5
    				][-3]
    				cnt: cnt + 1
    			)
    			| refinement! (cnt: cnt + 1)
    			| skip
    		]
    	]
    	unless empty? list [
    		list: insert list [0 0x0]
    		list: reduce ['if 'check? list]
    		repend native-ts [name list]
    	]
    ]

So let's say for a moment that this is a list containing all native functions followed by their list of refinements. We know that 'now is native so it will be on the list and thus res: select native-ts name will set res to the block containing all of its refinements.
This makes sense or the check will not be performed.

Refinements are encoded on the native stack as integers following the order by which they 
are defined in the spec block. 
Return value -1 means "not used", a value of 0 or positive value gives the position on the Red stack  
for optional arguments.

--NOT_IMPLEMENTED-- is defined in runtime/macros.reds

    #define --NOT_IMPLEMENTED--	[
    	fire [TO_ERROR(internal not-done)]
    ]

All other refinements than time are now resulting in a Not implemented error, reserved for future use.

    	dt: as red-date! stack/arguments
    	dt/header: TYPE_TIME
    	dt/time: platform/get-time utc >= 0 precise >= 0

dt is defined as a red-date! type 
the header is set to be type TYPE_TIME
dt/time is then set
this is done differently depending on platform, so it will be in platform context in function get-time. 
The get-time gets 2 arguments of type logic! utc >= 0 and precise >= 0


How is red-date! defined?
It is in runtime/structures.reds

    red-date!: alias struct! [
    	header [integer!]		;-- cell header
    	date	[integer!]		;-- year:16 (signed), month:4, day:5, TZ:7 (signed) 
    	time	[float!]		;-- 64-bit float
    ]


So what would we do for just getting date values?
First we need the date refinement to pass the test and not return not_implemented any more
We set the dt type to TYPE_DATE (Is this available yet? Possibly not, maybe trick it into a time type?)

And we retrieve the date using a platform/date function.

get-time is in runtime/platform/POSIX.reds

    get-time: func [
    	utc?	 [logic!]
    	precise? [logic!]
    	return:  [float!]
    	/local
    		time	[timeval!]
    		tm		[tm!]
    		micro	[float!]
    		t		[float!]
    ][
    	time: declare timeval!
    	gettimeofday time 0
    	tm: either utc? [gmtime as int-ptr! time][localtime as int-ptr! time]
    	micro: 0.0
    	if precise? [micro: as-float time/tv_usec]
    	t: as-float tm/hour * 3600 + (tm/min * 60) + tm/sec * 1000
    	t * 1E3 + micro * 1E3			;-- nano second
    ]

We see the utc? and precise? here again. 
Remember Rebol calculation? So here in

    	t: as-float tm/hour * 3600 + (tm/min * 60) + tm/sec * 1000

the times 1000 part is done after adding of tm/sec, so if micro is not zero the nano seconds are added on the place of the trailing zeroes.

	t * 1E3 + micro * 1E3			;-- nano second

And multiplying by 1E3 is creating the floating point.

## Date on FreeBSD?

On FreeBSD there is a date() function in the API documentation, perhaps for FreeBSD we can call that?

So should it become a function call using a #syscall compiler directive?

    process-syscall: func [defs [block!] /local name id spec pos][
    	unless block? defs [throw-error "#syscall expects a block! as argument"]
    	unless parse defs [
    		some [
    			pos: set name set-word! (check-func-name name: to word! name)
    			pos: set id   integer!
    			pos: set spec block!    (
    				check-specs/extend name spec
    				spec: copy spec
    				clear-docstrings spec
    				add-function 'syscall reduce [name none spec] 'syscall
    				append last functions id	
    							;-- extend definition with syscode
    			)
    		]
    	][
    		throw-error ["invalid syscall specification at:" pos]
    	]
    ]

Example syscall

    #syscall [
    	write: 4 [
    		fd		[integer!]
    		buffer	[c-string!]
    		count	[integer!]
    		return: [integer!]
    	]
    ]

The #syscall is also describes in the Red/System documentation [#syscall]( http://static.red-lang.org/red-system-specs-light.html#section-15.2)

The parse sets name to become the defined word (here "write") and id to become 4 (why 4?), the spec block is used to create a syscall


## An alternative when connected to the internet:

    get-date: function [
    	"Get date from unixtimestamp.com"
    	return: [string!]
    	/local
    		page
    		datestring [string!]
    		datearray
    ][
    	page: read http://www.unixtimestamp.com/index.php
    	get-today-rule: [ thru {seconds since Jan 01 1970. (UTC)} thru {<h3 class="text-danger">} copy datestring to " @ " to end]
    	parse page get-today-rule
    
    	datearray: split datestring "/"
    	rejoin [datearray/3 "-" datearray/1 "-" datearray/2]
    ]

Another smart solution could perhaps be first to create a hidden or dummy file and then take the file date from that?

I hope this inspires the readers. Suggestions improvements or implementations are very welcome!






