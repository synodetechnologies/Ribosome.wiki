Now that we have seen the DAL and API generation we're gonna see how we build the link between them in order to get a working CRUD application.
## Design
We're gonna use the 2 models of PartyOrganiser we've seen before :
![Party Organizer Data Model](https://raw.githubusercontent.com/synodetechnologies/Ribosome/master/img/PartyOrganizerDataModel.JPG)

![Party Organizer Api Model](https://raw.githubusercontent.com/synodetechnologies/Ribosome/master/img/PartyOrganizerApiModel.JPG)

With this 2 models we need to configure a mapping between them, so we create a C# class like this :

```c#
using PartyOrganiser.API.Objects;
using PartyOrganiser.BusinessObjects;
using SynodeTechnologies.BPMToolkit.Common.DesignerTools;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Designers
{
    public class MappingConfiguration : IMappingConfigurator
    {
        public void Configure(MappingContext context)
        {
            context.Map<AccessoriesV1, Accessory>()
            .Map<CarsV1, Car>()
            .Map<ContributionsV1, Contribution>()
                .FromMember(f => f.ContributionParts, t => t.ContributionPart)
            .Map<ContributionPartsV1, ContributionPart>()
                .FromMember(f => f.Contributor, t => t.People)
            .Map<ElectionsV1, Election>()
                .FromMember(f => f.Votes, t => t.Vote)
            .Map<LocalisationsV1, Localisation>()
            .Map<PartiesV1, Party>()
                .FromMember(f => f.SelectedLoc, t => t.SelectedLocalisation)
                .FromMember(f => f.PartyName, t => t.Name)
                .FromMember(f => f.Trips, t => t.Trip)
                .FromMember(f => f.PeoplesParty, t => t.Peoples)
            .Map<PeoplesV1, People>()
            .Map<StopsV1, Stop>()
                .FromMember(f => f.PeoplesParty, t => t.Passengers)
            .Map<TripsV1, Trip>()
                .FromMember(f => f.Stops, t => t.Stop)
            .Map<VotesV1, Vote>()
                .FromMember(f => f.Voter, t => t.People)
                .FromMember(f => f.ProposedLocalisation, t => t.Localisation)
            .Map<MediasV1, Media>()
        }
    }
}
```

What do we tell Ribosome here?
<br>
In order to create the mapping we must implement the interface **IMappingConfigurator** and the method :
```c#
public void Configure(MappingContext context)
```
Then we map the API object of the given context with the correponding Business object : 

```c#
context.Map<AccessoriesV1, Accessory>()
```
If the API and BO properties have the same name, no need to map explicitly the properties, but if names does not correspond we can map them like this : 
```c#
.FromMember(f => f.ContributionParts, t => t.ContributionPart)
```
FromMember have to follow the mapping of the entities, and you can add multiple mapping properties as shown before.
Whe then mapping is done, give it to Ribosome and he will generate the full working CRUD application!

## Configuration
## Code generated
## Next Step
[IoC, partials, customize the code and stay compatible with a code regeneration]()