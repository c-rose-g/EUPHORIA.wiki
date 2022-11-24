

        store = {
	session: {
		user: {
			id,
			username,
			firstName,
			lastName,
			email,
		},
	},

	Users: {
		id,
		username,
		firstName,
		lastName,
		email,
		shoppingCarts: {
			id: {
				id,
				shoppingCartItems: {
					id: {
						id,
						shoppingCartId,
						prodId,
						prodIdQuantity,
					},
				},
			},
		},
		purchaseHistories: {
			id: {
				id,
				prodId,
				prodIdQuantity,
				userId,
				datePurchased,
			},
		},
		currentUser: [sessionUserId],
	},

	Products: {
		allProducts: {
			id: {
				id,
				prodName,
				prodPrice,
				prodQuantity,
				prodPhotos: {
					id: {
						id,
						prodId,
						prodPhoto,
						prodColorName,
					},
				},
				prodDescription,
				reviews: {
					id: {
						prodName,
						userId,
						reviewMsg,
					},
				},
			},
		},
		oneProduct: {
			id,
			prodName,
			prodPrice,
			prodQuantity,
			prodPhotoId: {
				id: {
					prodId,
					prodPhoto,
					prodColorName,
				},
			},
			prodDescription,
			reviews: {
				id: {
					prodName,
					userId,
					reviewMsg,
				},
			},
		},
	},

	productPhotos: {
		id: {
			prodId,
			prodPhoto,
			prodColorName,
		},
	},
	shoppingCarts: {
		id,
		shoppingCartItems: {
			id: {
				id,
				shoppingCartId,
				prodId,
				prodIdQuantity,
			},
		},
	},

	shoppingCartItems: [id, shoppingCartId, prodId, prodIdQuantity],

	purchaseHistories: [id, prodId, prodIdQuantity, userId, datePurchased],

	Reviews: [id, userId, prodId, reviewMsg],
};
