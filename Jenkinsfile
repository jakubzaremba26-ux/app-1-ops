// Zmienne z jawnym typem (jak w Javie) oraz bez deklaracji typu (typowe dla Groovy).
int liczbaCalkowita = 42
double liczbaZmiennoprzecinkowa = 3.14
boolean wartoscLogiczna = true
char znak = 'G'
String tekst = "Witaj w Groovy"

def bezTypu = "Groovy sam wywnioskuje typ"
def lista = [1, 2, 3]

println "Liczba całkowita: $liczbaCalkowita"
println "Liczba zmiennoprzecinkowa: $liczbaZmiennoprzecinkowa"
println "Wartość logiczna: $wartoscLogiczna"
println "Znak: $znak"
println "Tekst: $tekst"
println "Zmienna bez typu: $bezTypu"
println "Lista: $lista"

println ""
println "Liczba argumentów: ${args.size()}"
if (args) {
    args.eachWithIndex { argument, indeks ->
        println "Argument $indeks: $argument"
    }
} else {
    println "Brak argumentów. Uruchom skrypt np.: groovy Main.groovy ala ma kota"
}
