The goal here is to introduce badges and celebrations, so that users are retained in the application. We would like to introduce a concept where users are excited to use the app and add more culture and liveliness to the app.

From a higher view, we should separate this into two concepts.
1. Badges.
2. Celebrations.

## Badges

The concept of badges is a persistent achievement attached to the user. If possible, we would like to make these ones dynamic where we can update them possibly reading those passes from a public folder depending on how secure the system is. Since this is just a reward mechanism I'm not really sure if we should be worried about users, manipulating the JS DOM and getting badges since after a quick refresh values are already situated accordingly. However, we would also like to ensure that some safety mechanism is prevalent like how we have in DB where read and rights are protected and all that kind of stuff.

An example of a badge would be when a property owner adds their first tenant, a badge would be displayed or attached to the user and under settings they can view their badge. At this time of research, we assume that badges would be no less than 10 and adding all those badges at random places might seem a bit to redundant. We can introduce a concept of profile which links back to settings under RentX, which is available option, but depending on what the UX design comes out to be, we might have to repurpose that a little bit.

### Workflow

Since we would need to manually manage the badges, we would need a DB to house the information and we can reuse what we already have. We would also want to make use of public folder if possible to add more badges in the future, which is just a pool of badges that the user can get accolades from. Once a accolade is met we should save the matching key securely in the database and every time the user load settings we would tally up the badge and display relevant information if the badge does not exist, we would not need to display the relevant information rather so that they had a badge which is now discarded. We would rather not really discord a badge, I'm not even sure if we would need to do that, but we would want to keep our options open.

## Celebrations

The concept of celebrations is just a simple, short-lived, visual feedback when something meaningful happens, letting the user know that an action was completed and they are getting rewarded for that action. Celebrations are not persistent therefore do not need to be saved. Anywhere and hence could be much easier to implement.

An example of celebration would be on the same scenario as where the property owner add their first tenant, a celebration, like a confetti would be displayed on the screen marking a success. This visual feedback enhances user experience in the application and I think it's a good step forward to build out a robust system.


### Workflow

Our first choice for maintaining browser celebrations would be an app in GitHub called `canvas-confetti`. I think this is a very simple and robust application, which can totally complete our requirement with ease instead of adding or scattering celebrations everywhere. We would rather want to keep it at one location and just utilize the celebration functions everywhere. 

#### Example Implementation

```
const celebrations = {
  badgeUnlocked: () => {
    confetti({
      particleCount: 120,
      spread: 80,
      startVelocity: 35,
      origin: { y: 0.65 },
    });
  },

  firstTenant: () => {
    confetti({
      particleCount: 150,
      spread: 100,
      colors: ["#4F46E5", "#22C55E", "#FACC15"],
      origin: { y: 0.6 },
    });
  },

  leaseSigned: () => {
    // different, more subtle celebration
  }
};
```

Use it like this - 

```
await createTenant(tenant);
celebrations.firstTenant();

```