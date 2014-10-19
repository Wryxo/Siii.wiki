**Siii** je jazyk v ktorom nezalezi na whitespace okrem povinnej 1 medzery medzi nazvami a klucovymi slovami a novym riadkom ako oddlovacom prikazov. 
Nazvy su retazce pismen, cisel a podtrznikov. Tieto nazvy su pouzite na pomenovanie premennych, tried a funckii.  
Znaky na oddelenie blokov kodu ako funkcie aleob cykly su: < a >
  
***

  
### Reserved keywords:  
	a  
	ak  
	alebo  
	inak  
	inakak  
	menom  
	nacitaj  
	nepravda  
	nova  
	nul  
	pokial  
	pokracuj  
	pravda  
	pre  
	prerus  
	super  
	toto  
	trieda  
	v  
	vrat  
	vypis  
 	zvonku  
  
***

### Comment:  
	single line:  
		# This is a comment  
	mutliline:  
		~# There  
		  might  
		  be  
		  more  
		  lines #~  
  
***

### Operators:  
	+,-,*,/,%,^,&,|  # add sub mul div mod xor and or
	==, <<, >>, <=, =>, !=   # equal, less than, more than, less equal, more equal, not equal  
	++, --, **, //, %%, &&, ||  # skrateny zapis x = x OP y  
	=  # priradenie  

 	Examples:  
 	int x = 7   
 	x++        # x = 8   
 	x // 2     # x = 4
 	x || 1     # x = 5
 	x && 3     # x = 1
  
***

### Basic data types:  
	nic, bool, int, char, string  
  
***

### Array:  
	type[size]  # zadeklaruje pole velkosti size daneho typu  
   	
 	Example:
 	int[10] array
 	array[0] = 1

***

### Variable declaration:  
	type menom varname  
	type menom varname = value  
  
***

### If statement:  
	ak (expression)  
		<  
		statement  
		statement  
		>  
	inakak (expression)  
		<  
		statement  
		statement  
		>  
	inak   
		<  
		statement  
		statement  
		>
  
***

### Loops:  
	pokial (expression)
		<    
		statement  
		statement  
		>  
  
	pre varname v {start,end}  
		<  
		statement  
		statement  
		>  
  
***

### Functions:  
	FunctionName return_type (type1 var1, type2 var2, type3 var3)  
		<  
		statement  
		statement  
		vrat expression  
		>   
  

***

### Other Data Types:  
 	type{size}   # zadeklaruje mnozinu velkosti size daneho typu  
 	
 	Example:
 	int{10} mnozina;
 	mnozina.add(1)  # prida do mnoziny prvok, vrati true/false ci sa to podarilo
 	mnozina.contains(1)  # zisti ci sa dany prvok nachadza v mnozine


***

### External Functions:
 	zvonku function_name return_type (arguments)