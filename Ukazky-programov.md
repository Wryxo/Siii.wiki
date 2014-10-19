### Prvocisla  
	int n = nacitaj()
	int i
	bool[100000] sito

	pre i v  {2, n-1}
	<
		ak (sito[i] == pravda) 
		<
			pokracuj
		> inak
		<
			vypis(i)
			int j = 2
			pokial (i*j < n)
			<
				sito[i*j] = pravda
			>
		>
	>

***

