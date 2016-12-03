Kernighan이 'The C Programming Language'에서 다음과 같이 Hash search를 설명한다.

>The algorithm is a hash search - the incoming name is converted into a small non-negative integer, which is then used to index into an array of pointers. - p143-144, The C Language Programming Language

Hash search라는 것은 문자열 입력을 받아서 '작은' 0을 포함한 양수를 출력하는 것으로 이 숫자를 어레이의 인덱스로 사용할 수 있다. 같은 개념을 요즘은 hash search 보다는 hash function이라고 부르는 것 같다. 어쨋든 가능한 작은 메모리와 빠른 인덱싱과 서칭을 만족하려면 이 숫자는 '가능한 중복되지 않는 작은 숫자'여야 한다.

이를 위해 테이블의 크기와 멀티플라이어에 프라임 넘버를 사용한다. 

    #define HASHSIZE 101

    /* hash: form hash value for string s */
    unsigned hash(char *s)
    {
      unsigned hashval;

      for (hashval = 0; *S != '\0'; s++)
        hashval = *s + 31 * hashval;
      return hashval % HASHSIZE;
    }

이 책에서 예로 든 것은 C의 define에서 쓰이는 것과 같은, name을 입력으로 할 때 그 것을 replace하는 defn을 찾는 테이블을 구현하는 것이다.

	/* table entry */
	struct nlist {
	  strcut nlist *next; /* next entry in chain */
	  char *name; /* defined name */
	  char *defn; /* replacement text */
	};

	static struct nlist *hashtab[HASHSIZE]; /* pointer table */

이 목표를 위해 두 펑션을 구현하는데 첫 번째는  hash table안에 name이 있는지 찾는 search라는 함수, 두 번째는 name이 hash table 안에 없을 경우 table에 넣는 install이라는 함수다

	/* lookup: look for s in hashtab */
	struct nlist *lookup(char *s)
	{
	  struct nlist *np;

	  for (np = hashtab[hash(s)]; np != NULL; np = np->next) {
		if(strcmp(s, np->name) == 0)
		  return np; /* found */
	  }
	  return NULL; /* not found */
	}

	/* install: put (name, defn) in hashtab */
	struct nlist *install(char *name, char *defn)
	{
	  struct nlist *np;
	  unsigned hashval;

	  if ((np = lookup(name)) == NULL) { /* not found */
		np = (struct nlist *)malloc(sizeof(*np));
		if (np == NULL || (np->name = strdup(name)) == NULL)
		  return NULL;
		hashval = hash(name);
		np->next = hashtab[hashval];
		hashtab[hashval] = np;
	  } else { /* already there */
		free((void *)np->defn); /* free previous defn */
	  if ((np->defn = strdup(defn)) == NULL)
		return NULL;
	  return np;
	}

구현은 직관적이라 어렵거나 더 설명이 필요한 부분은 없어 보이나, 지금 보니 install 펑션의 구현에는 memory leak을 일으킬 버그가 있다. 21번 째 줄에서 np != NULL 이나 strdup(name)이 NULL을 리턴하는 경우 이 평션은 그대로 NULL을 리턴해 버려서 20번 째 줄에서 malloc한 np를 free할 기회를 잃어 버린다. install 펑션의 defn에 NULL로 계속 콜 하는 경우이다.

name에 NULL로 콜하는 경우도 처리해 줘야 할 듯 하다.

Time complexity는 Search, insert 그리고 delete에 평균 O(1), worst case는 O(n)이다.

그나저나 Kernighan 아저씨가 42년생이다


