# snacksnap
# Firebase Studio

This is a NextJS starter in Firebase Studio.

To get started, take a look at src/app/page.tsx.
  "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
import type {Config} from 'tailwindcss';

const { fontFamily } = require("tailwindcss/defaultTheme")

export default {
  darkMode: ['class'],
  content: [
    './src/pages/**/*.{js,ts,jsx,tsx,mdx}',
    './src/components/**/*.{js,ts,jsx,tsx,mdx}',
    './src/app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      fontFamily: {
        body: ['var(--font-inter)', ...fontFamily.sans],
        headline: ['var(--font-inter)', ...fontFamily.sans],
        code: ['monospace'],
      },
      colors: {
        background: 'hsl(var(--background))',
        foreground: 'hsl(var(--foreground))',
        card: {
          DEFAULT: 'hsl(var(--card))',
          foreground: 'hsl(var(--card-foreground))',
        },
        popover: {
          DEFAULT: 'hsl(var(--popover))',
          foreground: 'hsl(var(--popover-foreground))',
        },
        primary: {
          DEFAULT: 'hsl(var(--primary))',
          foreground: 'hsl(var(--primary-foreground))',
        },
        secondary: {
          DEFAULT: 'hsl(var(--secondary))',
          foreground: 'hsl(var(--secondary-foreground))',
        },
        muted: {
          DEFAULT: 'hsl(var(--muted))',
          foreground: 'hsl(var(--muted-foreground))',
        },
        accent: {
          DEFAULT: 'hsl(var(--accent))',
          foreground: 'hsl(var(--accent-foreground))',
        },
        destructive: {
          DEFAULT: 'hsl(var(--destructive))',
          foreground: 'hsl(var(--destructive-foreground))',
        },
        border: 'hsl(var(--border))',
        input: 'hsl(var(--input))',
        ring: 'hsl(var(--ring))',
        chart: {
          '1': 'hsl(var(--chart-1))',
          '2': 'hsl(var(--chart-2))',
          '3': 'hsl(var(--chart-3))',
          '4': 'hsl(var(--chart-4))',
          '5': 'hsl(var(--chart-5))',
        },
        sidebar: {
          DEFAULT: 'hsl(var(--sidebar-background))',
          foreground: 'hsl(var(--sidebar-foreground))',
          primary: 'hsl(var(--sidebar-primary))',
          'primary-foreground': 'hsl(var(--sidebar-primary-foreground))',
          accent: 'hsl(var(--sidebar-accent))',
          'accent-foreground': 'hsl(var(--sidebar-accent-foreground))',
          border: 'hsl(var(--sidebar-border))',
          ring: 'hsl(var(--sidebar-ring))',
        },
      },
      borderRadius: {
        lg: 'var(--radius)',
        md: 'calc(var(--radius) - 2px)',
        sm: 'calc(var(--radius) - 4px)',
      },
      keyframes: {
        'accordion-down': {
          from: {
            height: '0',
          },
          to: {
            height: 'var(--radix-accordion-content-height)',
          },
        },
        'accordion-up': {
          from: {
            height: 'var(--radix-accordion-content-height)',
          },
          to: {
            height: '0',
          },
        },
      },
      animation: {
        'accordion-down': 'accordion-down 0.2s ease-out',
        'accordion-up': 'accordion-up 0.2s ease-out',
      },
    },
  },
  plugins: [require('tailwindcss-animate')],
} satisfies Config;
import { clsx, type ClassValue } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
mport data from './placeholder-images.json';

export type ImagePlaceholder = {
  id: string;
  description: string;
  imageUrl: string;
  imageHint: string;
};

export const PlaceHolderImages: ImagePlaceholder[] = data.placeholderImages;
{
  "placeholderImages": [
    {
      "id": "biryani",
      "description": "Aromatic Chicken Biryani",
      "imageUrl": "https://picsum.photos/seed/101/600/400",
      "imageHint": "biryani food"
    },
    {
      "id": "dosa",
      "description": "Crispy Masala Dosa",
      "imageUrl": "https://picsum.photos/seed/102/600/400",
      "imageHint": "dosa food"
    },
    {
      "id": "paneer_butter_masala",
      "description": "Creamy Paneer Butter Masala",
      "imageUrl": "https://picsum.photos/seed/103/600/400",
      "imageHint": "paneer curry"
    },
    {
      "id": "pizza",
      "description": "Cheesy Margherita Pizza",
      "imageUrl": "https://picsum.photos/seed/104/600/400",
      "imageHint": "pizza"
    },
    {
      "id": "pasta",
      "description": "Spicy Arrabiata Pasta",
      "imageUrl": "https://picsum.photos/seed/105/600/400",
      "imageHint": "pasta dish"
    },
    {
      "id": "noodles",
      "description": "Stir-fried Hakka Noodles",
      "imageUrl": "https://picsum.photos/seed/106/600/400",
      "imageHint": "hakka noodles"
    },
    {
      "id": "sushi",
      "description": "Fresh Sushi Platter",
      "imageUrl": "https://picsum.photos/seed/107/600/400",
      "imageHint": "sushi platter"
    },
    {
      "id": "salad",
      "description": "Healthy Greek Salad",
      "imageUrl": "https://picsum.photos/seed/109/600/400",
      "imageHint": "greek salad"
    },
    {
      "id": "ice_cream",
      "description": "Chocolate Fudge Ice Cream",
      "imageUrl": "https://picsum.photos/seed/110/600/400",
      "imageHint": "ice cream"
    },
    {
      "id": "cake",
      "description": "Rich Chocolate Cake",
      "imageUrl": "https://picsum.photos/seed/111/600/400",
      "imageHint": "chocolate cake"
    },
    {
      "id": "coffee",
      "description": "Hot Cappuccino",
      "imageUrl": "https://picsum.photos/seed/112/600/400",
      "imageHint": "coffee cup"
    },
    {
      "id": "juice",
      "description": "Fresh Orange Juice",
      "imageUrl": "https://picsum.photos/seed/113/600/400",
      "imageHint": "orange juice"
    },
    {
      "id": "chole_bhature",
      "description": "Spicy Chole Bhature",
      "imageUrl": "https://picsum.photos/seed/116/600/400",
      "imageHint": "chickpea curry"
    },
    {
      "id": "samosa",
      "description": "Crispy Vegetable Samosa",
      "imageUrl": "https://picsum.photos/seed/117/600/400",
      "imageHint": "samosa pastry"
    },
    {
      "id": "idli",
      "description": "Steamed Idli with Sambar",
      "imageUrl": "https://picsum.photos/seed/118/600/400",
      "imageHint": "steamed cake"
    },
    {
      "id": "manchurian",
      "description": "Gobi Manchurian",
      "imageUrl": "https://picsum.photos/seed/119/600/400",
      "imageHint": "cauliflower dish"
    },
    {
      "id": "lasagna",
      "description": "Hearty beef lasagna",
      "imageUrl": "https://picsum.photos/seed/120/600/400",
      "imageHint": "lasagna food"
    },
    {
      "id": "risotto",
      "description": "Creamy mushroom risotto",
      "imageUrl": "https://picsum.photos/seed/121/600/400",
      "imageHint": "risotto food"
    },
    {
      "id": "spring_rolls",
      "description": "Crispy vegetable spring rolls",
      "imageUrl": "https://picsum.photos/seed/122/600/400",
      "imageHint": "spring rolls"
    },
    {
      "id": "fried_rice",
      "description": "Chicken fried rice",
      "imageUrl": "https://picsum.photos/seed/123/600/400",
      "imageHint": "fried rice"
    },
    {
      "id": "butter_chicken",
      "description": "Rich butter chicken curry",
      "imageUrl": "https://picsum.photos/seed/124/600/400",
      "imageHint": "butter chicken"
    },
    {
      "id": "naan",
      "description": "Garlic naan bread",
      "imageUrl": "https://picsum.photos/seed/125/600/400",
      "imageHint": "naan bread"
    },
    {
      "id": "vada",
      "description": "Medu Vada with chutney",
      "imageUrl": "https://picsum.photos/seed/126/600/400",
      "imageHint": "lentil fritter"
    },
    {
      "id": "uttapam",
      "description": "Onion Uttapam",
      "imageUrl": "https://picsum.photos/seed/127/600/400",
      "imageHint": "rice pancake"
    },
    {
      "id": "tandoori_chicken",
      "description": "Smoky Tandoori Chicken",
      "imageUrl": "https://picsum.photos/seed/132/600/400",
      "imageHint": "tandoori chicken"
    },
    {
      "id": "gulab_jamun",
      "description": "Sweet Gulab Jamun",
      "imageUrl": "https://picsum.photos/seed/133/600/400",
      "imageHint": "indian dessert"
    },
    {
      "id": "vada_pav",
      "description": "Mumbai Vada Pav",
      "imageUrl": "https://picsum.photos/seed/134/600/400",
      "imageHint": "potato bun"
    },
    {
      "id": "rasam",
      "description": "Spicy Rasam Soup",
      "imageUrl": "https://picsum.photos/seed/135/600/400",
      "imageHint": "indian soup"
    },
    {
      "id": "ramen",
      "description": "Hot bowl of ramen",
      "imageUrl": "https://picsum.photos/seed/137/600/400",
      "imageHint": "ramen soup"
    },
    {
      "id": "teriyaki_chicken",
      "description": "Chicken teriyaki with rice",
      "imageUrl": "https://picsum.photos/seed/138/600/400",
      "imageHint": "teriyaki chicken"
    },
    {
      "id": "tempura",
      "description": "Crispy vegetable tempura",
      "imageUrl": "https://picsum.photos/seed/139/600/400",
      "imageHint": "vegetable tempura"
    },
    {
      "id": "bibimbap",
      "description": "Colorful Bibimbap bowl",
      "imageUrl": "https://picsum.photos/seed/140/600/400",
      "imageHint": "bibimbap bowl"
    },
    {
      "id": "kimchi_stew",
      "description": "Spicy Kimchi Stew",
      "imageUrl": "https://picsum.photos/seed/141/600/400",
      "imageHint": "kimchi stew"
    },
    {
      "id": "bulgogi",
      "description": "Grilled Beef Bulgogi",
      "imageUrl": "https://picsum.photos/seed/142/600/400",
      "imageHint": "beef bulgogi"
    },
    {
      "id": "korean_fried_chicken",
      "description": "Spicy Korean Fried Chicken",
      "imageUrl": "https://picsum.photos/seed/143/600/400",
      "imageHint": "fried chicken"
    },
    {
      "id": "pad_thai",
      "description": "Classic Pad Thai noodles",
      "imageUrl": "https://picsum.photos/seed/144/600/400",
      "imageHint": "pad thai"
    },
    {
      "id": "green_curry",
      "description": "Aromatic Thai green curry",
      "imageUrl": "https://picsum.photos/seed/145/600/400",
      "imageHint": "green curry"
    },
    {
      "id": "tom_yum",
      "description": "Spicy Tom Yum soup",
      "imageUrl": "https://picsum.photos/seed/146/600/400",
      "imageHint": "thai soup"
    },
    {
      "id": "massaman_curry",
      "description": "Rich Massaman curry",
      "imageUrl": "https://picsum.photos/seed/147/600/400",
      "imageHint": "massaman curry"
    }
  ]
}
