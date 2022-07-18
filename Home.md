Developers Ruby on Rails
Co-authored-by: acorzo <[alexecorzo@gmail.com](mailto:alexecorzo@gmail.com)>
Co-authored-by: jumaquba <[jumaquba@gmail.com](mailto:jumaquba@gmail.com)>
Co-authored-by: EdwardMD <[Edwardmi444@gmail.com](mailto:Edwardmi444@gmail.com)>
Co-authored-by: d1eg0dev <[diego@studiowd.com.mx](mailto:diego@studiowd.com.mx)>

Seed
Category.create(name: "Productos")
Category.create(name: "Servicios")

Subcategory.create(name: "Cabello", category_id:2)
Subcategory.create(name: "Uñas", category_id:2)
Subcategory.create(name: "Maquillaje", category_id:2)

Business.create(name: "Lindo Salon", nit: "906090", country: "Colombia", city: "Valledupar", 
                telephone: "5736407", email: "lindosalon@mail.com", user_id: 1)


Customer.create(dni:	"101",	full_name:	"Ivan Sampedro",	telephone:	"5700101",	birthday:	"10-abr",	email:	"ivan@mail.com", business_id: 1 )
Customer.create(dni:	"102",	full_name:	"Liz Barrena",	telephone:	"5700102",	birthday:	"20-nov",	email:	"liz@mail.com", business_id: 1)
Customer.create(dni:	"103",	full_name:	"Felicity Ramirez",	telephone:	"5700103",	birthday:	"13-feb",	email:	"felicity@mail.com", business_id: 1)
Customer.create(dni:	"104",	full_name:	"Evelyn Bravo",	telephone:	"5700104",	birthday:	"30-nov",	email:	"evelyn@mail.com", business_id: 1)
Customer.create(dni:	"105",	full_name:	"Sofia Torregrosa",	telephone:	"5700105",	birthday:	"12-sep",	email:	"sofia@mail.com", business_id: 1)
Customer.create(dni:	"106",	full_name:	"Ronaldo Benjumea",	telephone:	"5700106",	birthday:	"2-jun",	email:	"ronaldo@mail.com", business_id: 1)
Customer.create(dni:	"107",	full_name:	"Vivian Aguilar",	telephone:	"5700107",	birthday:	"3-oct",	email:	"vivian@mail.com", business_id: 1)
Customer.create(dni:	"108",	full_name:	"Daphnee Saez",	telephone:	"5700108",	birthday:	"10-nov",	email:	"daphnee@mail.com", business_id: 1)
Customer.create(dni:	"109",	full_name:	"Nora Navarro",	telephone:	"5700109",	birthday:	"19-sep",	email:	"nora@mail.com", business_id: 1)
Customer.create(dni:	"110",	full_name:	"Pedro Barrera",	telephone:	"5700110",	birthday:	"18-jul",	email:	"pedro@mail.com", business_id: 1)
                