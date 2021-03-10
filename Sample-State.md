{<br/>
    entities: {<br/>
        users: {<br/>
            1: {<br/>
                id: 1,<br/>
                username: "GuestAccount",<br/>
               }<br/>
            42: {<br/>
                id: 42,<br/>
                username: "sillykhajiit",<br/>
               }<br/>
        }<br/>
        games: {<br/>
            34: {<br/>
                id: 34,<br/>
                title: "The Elder Scrolls V: Skyrim Special Edition"<br/>
                description: "Join the thieves guild and be a stealth archer. There's also a main quest, probably.",<br/>
                developer: "Bethesda Game Studeos",<br/>
                publisher: "Bethesda Softworks",<br/>
                price: 3999, <br/>
              } <br/>
            12: {<br/>
                id: 12,<br/>
                title: "Stardew Valley"<br/>
                description: "Move out to the quaint countryside and start a farm! Befriend the Junimos to defeat the evil Joja Corp, and maybe find love along the way.",<br/>
                developer: "ConcernedApe,<br/>
                publisher: "ConcernedApe",<br/>
                price: 1499, <br/>
              } <br/>
            
        }<br/>
        reviews: {<br/>
            3: {<br/>
                id: 3,<br/>
                game_id: 12,<br/>
                author_id: 42,<br/>
                title: "Great game!"<br/>
                body: "Literally the best game ever. 10/10, would make all my friends buy it and play with me."<br/>
               }<br/>
            }<br/>
    }<br/>
    ui: {<br/>
        shoppingCart: [game_id: 34]<br/>
        // I thought this would hold a simple array of the games added. I am not sure 100% how I want to implement this yet. Save it in local storage maybe?
    }<br/>
    errors: {<br/>
        log-in: ["Invalid username or password. Please try again"],<br/>
        reviewForm: ["Review title cannot be blank"]
    }<br/>
    session: {<br/>
      current_user{ id: 42 }
    }<br/>
}