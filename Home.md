<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <script>
        class Rat{
            constructor(name,weight,speed){
                this.name = name;
                this.weight = weight;
                this.speed = speed;
                this.status = true;
            }
            // getName(){
            //     return this.name;
            // }
            // getSpeed(){
            //     return this.speed;
            // }
            // setStatus(_status){
            //     this.status = _status;
            // }
            setStatus(_status){
                this.status = status;
            }
            getStatus(){
                return this.status; 
            }
            call(){
                alert('chit, chit, chit')
            }
            
        }
        class Cat{
            constructor(name,weight,speed){
                this.name = name;
                this.weight = weight; 
                this.speed = speed; 
            }
            call(){
                alert('meo meo');
            }
            catchMouse(rat){
                if(this.speed > rat.speed){
                    rat.setStatus(true);     
                }
            }
            eat(rat){
                if(rat.getStatus()== true){
                    rat.setStatus(false);
                    rat.getStatus();
                    this.weight += rat.weight;
                    console.log(this.weight)
                }
            }
        }
        let rat_2 = new Rat("Jerry", 10, 3)
        let rat_1 = new Rat("A", 20,1)
        let cat = new Cat("Tom", 30, 4)
        //Tại sao con cat với con rat_2 không đúng điều kiện để bắt chuột (chỗ catchMouse(rat))
        console.log(rat.speed);
        console.log(cat.speed);
        cat.catchMouse(rat);
        cat.eat(rat);
    </script>
</body>
</html>