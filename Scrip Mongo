use ObligatorioMongo


db.ObligatorioMongo.insertMany([
{
    item:"Kiter",
    kiteId: 01,
    nombre: "Juan Gonzalez",
    pais:"Francia",
    edad:26,
    Nivel: 5
    },
    {
    item:"Kiter",
    kiteId: 02,
    nombre: "Mariana Vega",
     pais:"Argentina",
    edad:22,
    Nivel: 6
    },
      {
    item:"Kiter",
    kiteId: 03,
    nombre: "Miguel Rodriguez",
    pais:"Espania",
    edad:24,
    Nivel: 8
    },
        {
    item:"Fans",
    fanId: 01,
    nombre: "Santiago Suarez",
    Pais: "EEUU"
    },    {
    item:"Fans",
    fanId: 02,
    nombre: "Lucia Zeballos",
    Pais: "Australia"
    },    {
    item:"Fans",
     fanId: 03,
    nombre: "Emiliano Rodriguez",
    Pais: "Mexico"
    },
    
 {
    item:"Respuesta",
    kiteId: 01,
    fanId: 01,
    tipoInteraccion: "Texo"
    },
    /*repuesta de otro kite a ese kiter/posteo*/
     {
    item:"Respuesta",
    kiteId:01,
    kiteId:02,
    tipoInteraccion: "Texo"
    },
        /*repuesta de un fan a ese kiter/posteo*/
    {
    item:"Respuesta",
    kiteId:01,
    fanId: 02,
    tipoInteraccion: "Texo"
    },
       {
    item:"Respuesta",
    kiteId:01,
    fanId: 03,
    tipoInteraccion: "Texo"
    },
       {
    item:"Respuesta",
    kiteId:01,
    fanId: 02,
    tipoInteraccion: "Texo"
    },  {
    item:"Respuesta",
    kiteId:02,
    kiteId:03,
    tipoInteraccion: "Texo"
    }
   

]
)

db.ObligatorioMongo.find({})


db.ObligatorioMongo.aggregate([
    {
        //Seleccionamos el id del kiter
        $match: { $or: [{ kiteId: 01 }] }
    },
    {
        //agrupamos las interacciones por kiter y le sumamos 1
        $group: {
            _id: "$kiteId",
            cantidad_de_interacciones: { $sum: 1 }
        }
    },
    {
        //mostramos la cantidad de interacciones del kiter seleccionado
        $project: {
            _id: 0,
            kiteId_Seleccionado: "$_id",
            cantidad_de_interacciones: 1
        }
    }
])

db.ObligatorioMongo.aggregate([
    {
        //Seleccionamos el id del kiter
        $match: { $or: [{ kiteId: 02 }] }
    },
    {
        //agrupamos las interacciones por kiter y le sumamos 1
        $group: {
            _id: "$kiteId",
            cantidad_de_interacciones: { $sum: 1 }
        }
    },
    {
        //mostramos la cantidad de interacciones del kiter seleccionado
        $project: {
            _id: 0,
            kiteId_Seleccionado: "$_id",
            cantidad_de_interacciones: 1
        }
    }
])

db.ObligatorioMongo.aggregate([
    {
        //Seleccionamos el id del kiter
        $match: { $or: [{ kiteId: 03 }] }
    },
    {
        //agrupamos las interacciones por kiter y le sumamos 1
        $group: {
            _id: "$kiteId",
            cantidad_de_interacciones: { $sum: 1 }
        }
    },
    {
        //mostramos la cantidad de interacciones del kiter seleccionado
        $project: {
            _id: 0,
            kiteId_Seleccionado: "$_id",
            cantidad_de_interacciones: 1
        }
    }
])