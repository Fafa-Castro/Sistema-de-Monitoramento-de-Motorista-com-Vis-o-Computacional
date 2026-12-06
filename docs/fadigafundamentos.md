
# Fundamentação científica dos sinais de fadiga

Os três sinais que o sistema monitora têm respaldo na literatura sobre sonolência ao volante. O PERCLOS foi validado contra lapsos de atenção em privação de sono. Os fechamentos longos de pálpebra aumentam com as horas acordado e acompanham a piora da direção. O bocejo ocorre em estados de sonolência e é o sinal de sono que os motoristas mais relatam. O sistema usa os fechamentos prolongados como critério de SONOLÊNCIA e combina PERCLOS e bocejos num aviso antecipado de FADIGA.

## Sinais oculares

### PERCLOS

O PERCLOS nasceu em estudos de simulador da NHTSA como a proporção de um minuto em que os olhos ficam quase fechados ([Wierwille et al. 1994](https://rosap.ntl.bts.gov/view/dot/2578)). A validação de referência veio de um experimento de laboratório com 14 homens mantidos acordados por 42 horas. A cada 2 horas eles faziam uma tarefa de vigilância psicomotora (PVT) de 20 minutos, e os pesquisadores compararam nove métricas de seis tecnologias (EEG, monitores de piscada, posição da cabeça e PERCLOS) com os lapsos na PVT. O PERCLOS foi testado com dois limiares de fechamento, 70% (P70) e 80% (P80), e as duas versões tiveram resultados semelhantes. Ele teve a maior coerência com os lapsos entre todas as tecnologias, com correlações de Pearson entre blocos de 0,67 a 0,97 nos sujeitos avaliados (P80), e correlacionou mais com os lapsos do que a sonolência relatada pelos próprios voluntários ([Dinges et al. 1998, FHWA-MCRT-98-006](https://rosap.ntl.bts.gov/view/dot/113)).

Uma revisão recente confirma esse quadro em estudos posteriores de privação de sono, nos quais o PERCLOS acompanhou o perfil de lapsos melhor que outros índices, e o descreve como um dos índices mais validados para detecção passiva de sonolência ([Abe 2023](https://doi.org/10.1093/sleepadvances/zpad006)). A mesma revisão registra que alguns estudos já calcularam o PERCLOS a partir do próprio EAR, como faz este projeto.

### Fechamentos longos e duração da piscada

A duração dos fechamentos de pálpebra cresce de forma consistente com o tempo acordado e prediz erros de direção. Em 20 motoristas profissionais acordados por 24 horas, episódios de olho ≥80% fechado por ≥1 s foram de 0 s/h (mediana) após 3 h acordados para 34 s/h após 23 h. Depois de 17 h, episódios de 6 s ficaram comuns, e depois de 20 h surgiram episódios de 7 a 18 s. A frequência desses episódios correlacionou com a variação da posição lateral na faixa (r = 0,60), o tempo de frenagem (r = 0,50) e as colisões no simulador (r = 0,43) ([Alvaro et al. 2016](https://doi.org/10.5664/jcsm.6044)).

Em pista real, 12 participantes dirigiram 2 horas descansados e após 32 a 34 horas acordados. Na privação, as saídas de faixa aumentaram 3,7 vezes, a duração total da piscada subiu 65 ms e a taxa de fechamentos longos ficou 2,9 vezes maior. Na janela de 15 minutos, a taxa de fechamentos longos foi o melhor preditor de saída de faixa (OR padronizado 5,85) ([Shekari Soleimanloo et al. 2019](https://doi.org/10.5664/jcsm.7918)). Estudos de simulador com EOG chegam ao mesmo resultado: duração de piscada e medidas de fechamento estiveram entre os indicadores mais sensíveis à privação parcial de sono e ao horário noturno ([Åkerstedt et al. 2010](https://doi.org/10.1111/j.1365-2869.2009.00796.x); [Caffier et al. 2003](https://doi.org/10.1007/s00421-003-0807-5)).

O efeito também aparece fora do simulador. Em estrada real com tráfego, dirigir de madrugada aumentou a duração da piscada, a sonolência no EEG e a sonolência relatada, e a duração da piscada também cresceu com o tempo ao volante ([Sandberg et al. 2011](https://doi.org/10.5665/sleep.1270)). Num estudo em rodovia com 89 motoristas, a direção noturna com privação de sono elevou de forma marcada a duração da piscada e o PERCLOS ([Ahlström et al. 2021](https://doi.org/10.1016/j.aap.2021.106058)). A duração da piscada varia muito entre pessoas ([Ingre et al. 2006](https://doi.org/10.1111/j.1365-2869.2006.00504.x)), o que sustenta a calibração individual do limiar de olho fechado feita pelo sistema.

## Bocejo

O bocejo ocorre em estados de sonolência. Em pessoas sonolentas tentando ficar acordadas em sala escura, os bocejos apareceram em períodos com mais atividade delta no EEG, isto é, com mais sonolência ([Guggisberg et al. 2007](https://doi.org/10.1016/j.bbr.2007.01.027); revisão em [Guggisberg et al. 2010](https://doi.org/10.1159/000307079)). Num estudo com polissonografia, 41 pessoas parcialmente privadas de sono registravam a cada 2 minutos seus sinais de sono, bocejos incluídos, e esses relatos foram mais frequentes antes dos episódios reais de sono do que antes de intervalos sem sono ([Kaplan et al. 2007](https://doi.org/10.1016/j.sleep.2007.02.001)).

Entre motoristas, numa pesquisa telefônica com 1.518 condutores australianos, o bocejo foi o sinal de sono mais relatado (87,9%) e o mais associado a continuar dirigindo com sono (OR 3,38) ([Watling et al. 2015](https://doi.org/10.1016/j.aap.2015.08.022)). Por aparecer cedo, ele se presta ao papel de aviso antecipado que o sistema lhe dá dentro da FADIGA. Para testar o detector de bocejo existe o YawDD, um conjunto de vídeos de motoristas em carro real bocejando, falando e cantando ([Abtahi et al. 2014](https://doi.org/10.1145/2557642.2563678)).

## Implementação no projeto

O sistema mede a abertura dos olhos pelo EAR, calculado a partir de seis pontos de referência de cada olho ([Soukupová & Čech 2016](https://vision.fe.uni-lj.si/cvww2016/proceedings/papers/05.pdf)), e calibra o limiar de olho fechado para cada motorista. A SONOLÊNCIA dispara com olhos fechados de forma contínua por 2 s, o sinal com associação mais direta com erro de direção. A FADIGA combina PERCLOS numa janela de um minuto e frequência de bocejos medida pelo MAR. Os limiares de 15% de PERCLOS, 3 bocejos em 5 minutos e MAR > 0,6 são parâmetros definidos pelo projeto e ajustados com os vídeos de teste.

## Referências

- Abe T. (2023). PERCLOS-based technologies for detecting drowsiness: current evidence and future directions. *Sleep Advances* 4(1). https://doi.org/10.1093/sleepadvances/zpad006
- Abtahi S., Omidyeganeh M., Shirmohammadi S., Hariri B. (2014). YawDD: a yawning detection dataset. *ACM MMSys*. https://doi.org/10.1145/2557642.2563678
- Ahlström C., Zemblys R., Jansson H., Forsberg C. et al. (2021). Effects of partially automated driving on the development of driver sleepiness. *Accid Anal Prev* 153:106058. https://doi.org/10.1016/j.aap.2021.106058
- Åkerstedt T. et al. (2010). Reaction of sleepiness indicators to partial sleep deprivation, time of day and time on task in a driving simulator: the DROWSI project. *J Sleep Res* 19(2):298–309. https://doi.org/10.1111/j.1365-2869.2009.00796.x
- Alvaro P.K., Jackson M.L., Berlowitz D.J., Swann P., Howard M.E. (2016). Prolonged eyelid closure episodes during sleep deprivation in professional drivers. *J Clin Sleep Med* 12(8):1099–1103. https://doi.org/10.5664/jcsm.6044
- Caffier P.P., Erdmann U., Ullsperger P. (2003). Experimental evaluation of eye-blink parameters as a drowsiness measure. *Eur J Appl Physiol* 89:319–325. https://doi.org/10.1007/s00421-003-0807-5
- Dinges D.F. et al. (1998). PERCLOS: a valid psychophysiological measure of alertness as assessed by psychomotor vigilance. FHWA TechBrief FHWA-MCRT-98-006. https://rosap.ntl.bts.gov/view/dot/113
- Guggisberg A.G., Mathis J., Herrmann U.S., Hess C.W. (2007). The functional relationship between yawning and vigilance. *Behav Brain Res* 179(1):159–166. https://doi.org/10.1016/j.bbr.2007.01.027
- Guggisberg A.G., Mathis J., Hess C.W. (2010). Interplay between yawning and vigilance: a review of the experimental evidence. *Front Neurol Neurosci* 28:47–54. https://doi.org/10.1159/000307079
- Ingre M., Åkerstedt T., Peters B., Anund A., Kecklund G. (2006). Subjective sleepiness, simulated driving performance and blink duration: examining individual differences. *J Sleep Res* 15(1):47–53. https://doi.org/10.1111/j.1365-2869.2006.00504.x
- Kaplan K.A., Itoi A., Dement W.C. (2007). Awareness of sleepiness and ability to predict sleep onset: can drivers avoid falling asleep at the wheel? *Sleep Med* 9(1):71–79. https://doi.org/10.1016/j.sleep.2007.02.001
- Sandberg D., Anund A., Fors C., Kecklund G., Karlsson J.G., Wahde M., Åkerstedt T. (2011). The characteristics of sleepiness during real driving at night: a study of driving performance, physiology and subjective experience. *Sleep* 34(10):1317–1325. https://doi.org/10.5665/sleep.1270
- Shekari Soleimanloo S. et al. (2019). Eye-blink parameters detect on-road track-driving impairment following severe sleep deprivation. *J Clin Sleep Med* 15(9):1271–1284. https://doi.org/10.5664/jcsm.7918
- Soukupová T., Čech J. (2016). Real-time eye blink detection using facial landmarks. *21st Computer Vision Winter Workshop*. https://vision.fe.uni-lj.si/cvww2016/proceedings/papers/05.pdf
- Watling C.N., Armstrong K.A., Smith S.S. et al. (2015). Examining signs of driver sleepiness, usage of sleepiness countermeasures and the associations with sleepy driving behaviours and individual factors. *Accid Anal Prev* 85:22–29. https://doi.org/10.1016/j.aap.2015.08.022
- Wierwille W.W., Wreggit S.S., Kirn C.L., Ellsworth L.A., Fairbanks R.J. (1994). Research on vehicle-based driver status/performance monitoring: development, validation, and refinement of algorithms for detection of driver drowsiness. NHTSA DOT HS 808 247. https://rosap.ntl.bts.gov/view/dot/2578
