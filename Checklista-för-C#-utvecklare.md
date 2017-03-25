Hur ska man kunna hålla reda på alla designmönster, principer, riktlinjer, konventioner, akronymer och praxis när man kodar? För att inte tala om företagsstandarder, teamöverenskommelser och besynnerliga saker som externa beroenden försätter dig i?

Alla utvecklares dröm är att få börja på ett nytt blankt blad. Med nyvunnen erfarenhet från senaste projektet vill man den här gången göra rätt från början. I realiteten har man inte möjlighet till nystart särskilt ofta, men det finns massor med roliga saker att göra i en lösning som förvaltas. Jag lovar!
Jag är en varm anhängare av att skriva läsbar kod, konsekvent formatering samt att aldrig sluta refaktorera. Jag har också lärt mig på senare tid att kodgranskning, och de diskussioner det brukar resultera i, höjer kvalitén mer än man först anar.


Så, hur är denna artikel tänkt att fungera? Vad är den och vad är den inte? Punkterna utgår från en webblösning med Visual Studio, C#, ASP.NET, epi och ReSharper. De tar upp saker som ofta diskuteras i team eller är typiska som missas i kod. Det är inte en komplett redogörelse för SOLID eller designmönster. De finns andra med djuplodade artiklar för det. Den tar inte heller upp några riktlinjer för frontend-utveckling med JavaScript, CSS etcetera

***
### Mindset

"Always code as if the guy who ends up maintaining your code will be a violent psychopath who knows where you live." / John F. Woods, 1991-09-25

"Any fool can write code that a computer can understand. Good programmers write code that humans understand." / Martin Fowler. Refactoring: Improving the design of existing code.

***
### Namnkonventioner

Om inget annat sägs eller andra teamöverenskommelser finns, följ Microsofts namngivning, dokumentation och guider. Harmonisera med .NET ramverket.

* [Naming Guidelines](http://www.dofactory.com/reference/csharp-coding-standards)
* C# Coding Standards and Naming Conventions

***
### Språkkonventioner och checklista - generellt

1. Återanvändning av kod  
Om ett kodblock används på mer än ett ställe, eller kommer att göra det, gör det till generiska metoder. Placera koden i relaterade klasser så andra utvecklare kan börja använda dem.
    * [Designing Code for Reusability](http://msdn.microsoft.com/en-us/library/office/aa140806(v=office.10).aspx)

1. Läsbar kod  
Skriv så att en utvecklare som börjar i teamet om sex månader förstår. Koden här är exempel på många fel på ett och samma ställe. Exemeplvis namngivning, ansvarsområde för klass, magiska siffror, upprepningar, ska 0 returneras om type är utanför intervall etcetera.  

    &#x274C; Undvik:
    ```csharp
    for (int i = 0 ; i < 10; i++)
    {
         // Code to execute.
    }
    ```
    &#x2705; Undvik: