Puisque je suis assez familiarisé avec la programmation orientée objet, je vais probablement définir, au long de ce projet, plusieurs structures qui vont m'être utiles à la compréhension et à la lisibilité du code.  

# Sample
La première structure que je définis est celle qui caractérise un "sample", autrement dit un enregistrement.  
On associe à un sample :  
- un nom
- un fichier
- une fréquence d'échantillonnage
- une résolution d'échantillonnage
- un nombre de canaux
- un nombre d'échantillons

Certains diront que Sample veut déjà dire échantillon, et que ce nom n'est pas adapté pour un enregistrement (qui est composé d'échantillons). J'ai préféré garder le terme Sample qui est un court enregistrement d'une musique utilisé dans une autre (utilisé par les Daft Punk et pleins d'autres artistes) dans le domaine musical, car c'est plus parlant pour moi.  
Je définis cette structure dans le fatfs.h de la manière suivante :  
```
typedef struct Sample Sample;
struct Sample{
	char nom[10];  
	FIL fichier;  
	uint16_t samplerate; //in Hz  
	uint8_t samplelength; //in bytes  
	uint8_t numchannels; //1 : mono, 2: stereo  
	uint32_t numsamples; //nombre d'échantillons  
};
```
Je voulais, à la base, définir cette structure dans le `main.h` mais je recevais un message d'erreur expliquant que le type `FIL` n'était pas reconnu, bien que le header le définissant (`ff.h`) soit inclus.  

Le type `FIL` permet de caractériser le fichier sur lequel on va écrire les données du sample. Il est utile pour les fonctions d'écriture/lecture fournies par la bibliothèque. Son stockage est nécessaire puisque l'on ne peut pas écrire d'un seul coup les données du fichier ; on va faire appel plusieurs fois à la fonction d'écriture.  

# Slot
Je définis ensuite les _slots_ qui sont les emplacements de l'écran sur lesquels l'utilisateur va gérer les enregistrements. On associe à un slot :  
- un numéro
- un sample
- une abscisse de coin haut gauche
- une ordonnée de coin haut gauche
- une longueur de côté

Cela permettra d'afficher des informations directement à l'emplacement souhaité et de pouvoir effectuer les opérations d'enregistrement à partir de la structure du sample.  
![Slots](https://github.com/thomasmong/Looper/blob/main/slots.jpg)