```Javascript
{
    entities: {
        parks: {
            1: {
                id: 1
                park_name: "Rocky Mountain National Park"
                location_coordinates : "25N 34E"
                description: "Looking for a great trail in Rocky Mountain National Park, Colorado? AllTrails has 246 great hiking trails, trail running trails, dogs no trails and more, with hand-curated trail maps and driving directions as well as detailed reviews and photos from hikers, campers, and nature lovers like you. Ready for some activity? There are 121 moderate trails in Rocky Mountain National Park ranging from 0.8 to 39 miles and from 7,805 to 13,316 feet above sea level. Start checking them out and you'll be out on the trail in no time!"
                acreage: 250,000
                contact: 123-456-7890
                park_type: "National Park"
                country: "United States of America"
                hike_ids: [1,4,6]
            },
            2: {
                id: 2
                park_name: "Zion National Park"
                location_coordinates : "45N 10E"
                description: "Looking for a great trail in Zion National Park, Utah? AllTrails has 113 great hiking trails, trail running trails, dogs no trails and more, with hand-curated trail maps and driving directions as well as detailed reviews and photos from hikers, campers, and nature lovers like you. Ready for some activity? There are 47 moderate trails in Zion National Park ranging from 0.7 to 19 miles and from 3,661 to 7,463 feet above sea level. Start checking them out and you'll be out on the trail in no time!"
                acreage: 150,000
                contact: 987-654-3210
                park_type: "National Park"
                country: "USA"
                hike_ids: [2,3,5]
            }
        },
        hikes:{
            1: {
                id:1
                park_id: 1
                name: "Emerald Lake Trail"
                location_coordinates: "25N 34E"
                descriptors: [hike, rocky, mountain, steep] *ASK EVAN ABOUT THIS*
                description: "Emerald Lake Trail is a 3.2 mile heavily trafficked out and back trail located near Estes Park, Colorado that features a lake and is rated as moderate. The trail is primarily used for hiking and snowshoeing and is best used from June until October."
                length: 3.2
                elevation gain: 700
                route_type: "Out & Back"
                country: "USA"
                state: "CO"
            },
            2: {
                id:2
                park_id: 2
                name: "Angels Landing Trail"
                location_coordinates: "25N 34E"
                descriptors: [hike, rocky, mountain, steep]
                description: "Angels Landing Trail is a 4.4 mile heavily trafficked out and back trail located near Springdale, Utah that features a river and is rated as difficult. The trail is primarily used for hiking and nature trips and is best used from February until October."
                length: 4.4
                elevation gain: 1604
                route_type: "Out & Back"
                country: "USA"
                state: "UT"
            }
        },
        users: {
            1: {
                id: 1
                email: "jonb@AppAcademy.io"
                first_name: "Jon"
                last_name: "B"
                bio: "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat."
            },
            2: {
                id: 2
                email: "evanl@AppAcademy.io"
                first_name: "Evan"
                last_name: "L"
                bio: "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat."
            }
        },
        reviews: {
            1: {
                id: 1
                user_id: 2
                hike_id: 1
                rating: 4.5
                review: "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat."
                descriptor: [difficult, long, tiring, rocky]
                hike_date: 2021-01-01
            },
            2: {
                id: 2
                user_id: 1
                hike_id: 2
                rating: 3
                review: "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat."
                descriptor: [easy, family-oriented, dog-friendly]
                hike_date: 2019-10-09
            }
        },
        photos: {
            1: {
                id: 1
                park_id: 1
                hike_id: 1
                user_id: 2
                url: "bluesky.jpg"
            },
            2: {
                id: 2
                park_id: 2
                hike_id: 2
                user_id: 1
                url: "greemmountain.png"
            },
            3: {
                id: 3
                park_id: 1
                hike_id: 1
                user_id: 2
                url: "redsun.svg"
            }
        }
    },
    session: { currentUserId: 1},
    errors: {
        session:["Invalid Credentials. Re-enter your Username and Password"],
        user:["Password too short"],
        reviews:["Descriptors left blank", "No rating given", "Text body empty"]
    }
}