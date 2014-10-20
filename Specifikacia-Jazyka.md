**Siii** je jazyk v ktorom nezalezi na whitespace okrem povinnej 1 medzery medzi nazvami a klucovymi slovami a novym riadkom ako oddlovacom prikazov. 
Nazvy su retazce pismen, cisel a podtrznikov. Tieto nazvy su pouzite na pomenovanie premennych, tried a funckii.  
Znaky na oddelenie blokov kodu su: < a > . Premenne su platne v bloku v ktorom boli deklarovane, odkazovanie sa na premennu v inom bloku sposobi vynimku, to iste plati aj pre pole.
  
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
 	x ++ 1     # x = 8   
 	x // 2     # x = 4
 	x || 1     # x = 5
 	x && 3     # x = 1
  
***

### Basic data types:  
	nic, bool, int, char, string  
  
***

### Array:  
	type[]  # zadeklaruje pole velkosti size daneho typu  
   	
 	Example:
 	int[] array  
 	int[] array2  
 	array.add(3)  
 	array.add(2)    
 	array.add(1)  
 	array2.add(1)
 	array.add(array)  # array2 = [1, 3, 2, 1]   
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
	def FunctionName return_type (type1 var1, type2 var2, type3 var3)  
		<  
		statement  
		statement  
		vrat expression  
		>   
  

***

### Other Data Types:  
 	type{size}   # zadeklaruje mnozinu velkosti size daneho typu  
 	
 	Example:
 	int{} mnozina  
 	int{} mnozina2  
 	mnozina.add(1)  # prida do mnoziny prvok, vrati true/false ci sa to podarilo  
 	mnozina2.add(2)  
 	mnozina2.add(1)  
 	mnozina2.add(3)  
 	mnozina.add(mnozina2)  # mnozina = {1, 2, 3}  
 	mnozina.contains(1)  # zisti ci sa dany prvok nachadza v mnozine  

***

### External Functions:
 	zvonku function_name return_type (arguments)