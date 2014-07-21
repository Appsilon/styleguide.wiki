# Creating Mongoose models with TypeScript #

If you write project in TypeScript, it seems natural to expect that all models you use are strongly-typed. On the other side, you may often need to have them loosely coupled to the backend - for example to share them between client and server or multiple applications. There is a way to design your models so that they are interchangeable when needed yet useful when you need full-fledged Mongoose ORM functionality.

## Designing an interface ##

For this guide, we'll want to create an `User` object. Let's start with creating a POJO interface for all `User` objects:

````
interface IUser {
	email: string;
	password: string;
	displayName: string;
};

export = IUser;
````

I'll refer to this file further as `IUser.ts`. 