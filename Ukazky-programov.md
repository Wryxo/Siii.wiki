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

### Sort

	def MergeSort int[] (int[] array)
	<
		int[] left
		int[] right
		int[] result
		ak (m.dlzka <= 1)
		<
			vrat m
		> 
		inak 
		<
			int middle = m.dlzka / 2
			int i
			pre i v {0, middle}
			<
				left.add(m[i])
			>
			pre i v {middle+1, m.dlzka - 1}
			<
				right.add(m[i])
			>
			left = MergeSort(left)
			right = MergeSort(right)
			result.add(left)
			result.add(right)
			vrat result
		>
	>

	int n = nacitaj()
	int i
	int[] pole
	pre i v {1, n}
	<
		pole.add(nacitaj())
	>
	pole = MergeSort(pole)
	pre i v {0, n-1}
	<
		vypis(pole[i])
	>

***

